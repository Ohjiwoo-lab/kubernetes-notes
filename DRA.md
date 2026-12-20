<img width="1073" height="582" alt="image" src="https://github.com/user-attachments/assets/2066c3c3-5b70-4d7a-943b-f1163fd6cb4f" /> <br>

# DRA로 파드에 GPU 할당받는 과정

1. ResourceSlice 정의
- 노드가 가지고 있는 장치 목록(인벤토리)
- 여기에 등록이 되어있어야 스케줄러를 통해 할당이 가능
- DRA 드라이버의 kubelet-plugin이 노드의 GPU를 탐지해서 자동으로 생성•갱신

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceSlice
metadata:
  name: gpu-node01-gpu.nvidia.com-xxxxx
spec:
  driver: gpu.nvidia.com    // 어떤 드라이버가 생성했는지
  nodeName: gpu-node01      // 어느 노드의 장치인지
  pool:                     // 장치 묶음 단위
    name: gpu-node01
    generation: 1
    resourceSliceCount: 1
  devices:                  // 장치마다 attributes/capacity 존재, 셀렉터의 CEL이 여기를 참조
  - name: gpu-0
    attributes:
      productName: {string: "NVIDIA H200"}
      architecture: {string: "Hopper"}
      driverVersion: {version: "570.86.15"}
    capacity:
      memory: {value: 141Gi}
  - name: gpu-1
    ...
```

2. CDI 정의
- Container Device Interface
- GPU 장치를 컨테이너에서 사용하려면 무엇을 해야하는지 (장치파일, 마운트, 환경변수) 적어둔 표준 스펙
- ResourceSlice 처럼 DRA 드라이버의 kubelet-plugin이 생성함
- `/etc/cdi/` 또는 `/var/run/cdi/` 하위에 존재

```yaml
cdiVersion: "0.6.0"
kind: nvidia.com/gpu
devices:
- name: "0"
  containerEdits:
    deviceNodes:
    - path: /dev/nvidia0
containerEdits:          # 모든 장치 공통
  deviceNodes:
  - path: /dev/nvidiactl
  - path: /dev/nvidia-uvm
  mounts:
  - hostPath: /usr/lib64/libcuda.so.570.86.15
    containerPath: /usr/lib64/libcuda.so.570.86.15
  env:
  - NVIDIA_VISIBLE_DEVICES=void
  hooks:
  - hookName: createContainer
    path: /usr/bin/nvidia-cdi-hook
    args: [...]
```

3. DeviceClass 정의
- ResourceSlice에 등록된 장치 중 특정 조건을 가진 장치로 그룹화해놓은 것
- DRA 드라이버를 설치하면 기본 클래스가 함께 설치됨
  - GPU 전체 : gpu.nvidia.com
  - MIG 파티션 : mig.nvdia.com
- 클러스터 관리자가 직접 생성 가능 (ex. H200 GPU만, 메모리 80Gi 이상만)
- 사용자는 `deviceClassName`으로 간단하게 가져와서 사용할 수 있음

```yaml
   apiVersion: resource.k8s.io/v1
   kind: DeviceClass
   metadata:
     name: gpu.nvidia.com
   spec:
     selectors:
     - cel:            // 조건 정의
       expression: device.driver == "gpu.nvidia.com" && device.attributes["gpu.nvidia.com"].type == "gpu"
```

4. ResourceClaim 정의 및 할당
- 사용자가 특정 조건의 장치를 요청
- DeviceClass를 반드시 지정해야 함
- 스케줄러는 DeviceClass의 CEL과 ResourceClaim의 CEL을 참조하여 할당할 장치를 선택

1) ResourceClaim을 직접 참조
```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata:
  name: shared-gpu
spec:
  devices:
    requests:
    - name: gpu
      exactly:
        deviceClassName: gpu.nvidia.com
---
# Pod
spec:
  resourceClaims:
  - name: gpu
    resourceClaimName: shared-gpu
```
- 파드가 삭제되어도 Claim은 삭제되지 않음
- 여러 파드에서 Claim을 공유할 수 있는데, 이 경우 동일한 GPU 카드를 공유하게 됨
- Claim 당 GPU 장치는 1개가 매핑되므로 동일한 스펙의 다른 GPU 카드를 할당하고 싶다면, 동일한 내용으로 Claim을 추가로 생성해야 함

2) ResourceClaimTemplate 사용
```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata:
  name: single-gpu
spec:
  spec:
    devices:
      requests:
      - name: gpu
        exactly:
          deviceClassName: gpu.nvidia.com
---
apiVersion: v1
kind: Pod
metadata:
  name: gpu-test
spec:
  resourceClaims:
  - name: gpu
    resourceClaimTemplateName: single-gpu
  containers:
  - name: cuda
    image: nvidia/cuda:12.4.1-base-ubuntu22.04
    command: ["nvidia-smi"]
    resources:
      claims:
      - name: gpu
```
- 파드가 생성될 때마다 그 파드 전용 ResourceClaim이 자동으로 생성
- 파드가 삭제되면 Claim도 함께 삭제

5. Scheduler: 조건에 맞는 GPU 할당
- kube-scheduler가 DeviceClass + ResourceClaim을 참조하여 조건에 맞는 GPU를 할당
- ResourceSlice에 정의된 리소스만 할당 가능
- 할당 결과는 Claim `status.allocation`에 기록됨

6. kubelet: GPU 할당 요청 처리
- kubelet이 API Server를 통해 Pod•Claim 할당 결과를 모니터링하다 할당이 되면 DRA 드라이버에 CDI devce ID를 요청
- CDI 정보를 포함하여 컨테이너 런타임에 GPU 할당 요청을 보냄

7. Container Runtime: GPU 환경 주입
- 컨테이너 런타임은 kubelet에서 받은 CDI 스펙에 정의되어 있는 내용을 토대로 컨테이너에 GPU 환경을 주입
- /dev/nvidia* 장치파일, 라이브러리, 환경변수 등
