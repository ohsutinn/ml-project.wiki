## 1) 문제 발생

클러스터에서 아래 이벤트가 **반복적으로 발생**했다.

```bash
kubectl describe node k8s-worker1 | egrep -i "DiskPressure|ephemeral-storage|EvictionThresholdMet|NodeHasDiskPressure" -n
29:  DiskPressure         True    Sat, 31 Jan 2026 11:21:50 +0900   Sat, 31 Jan 2026 11:21:50 +0900   KubeletHasDiskPressure       kubelet has disk pressure
37:  ephemeral-storage:  20796Mi
46:  ephemeral-storage:  19625567814
99:  ephemeral-storage  0 (0%)       0 (0%)
107:  Warning  EvictionThresholdMet       54m                   kubelet  Attempting to reclaim memory
112:  Warning  EvictionThresholdMet       9m13s (x5 over 55m)   kubelet  Attempting to reclaim ephemeral-storage
113:  Normal   NodeHasDiskPressure        9m5s (x4 over 55m)    kubelet  Node k8s-worker1 status is now: NodeHasDiskPressure
115:  Normal   NodeHasNoDiskPressure      3m58s (x7 over 167m)  kubelet  Node k8s-worker1 status is now: NodeHasNoDiskPressure
119:  Normal   NodeHasNoDiskPressure      3m18s                 kubelet  Node k8s-worker1 status is now: NodeHasNoDiskPressure
124:  Warning  EvictionThresholdMet       5s                    kubelet  Attempting to reclaim ephemeral-storage
125:  Normal   NodeHasDiskPressure        4s                    kubelet  Node k8s-worker1 status is now: NodeHasDiskPressure
```

### ✅ 핵심 메시지

```text
DiskPressure True ... KubeletHasDiskPressure
Warning  EvictionThresholdMet ... Attempting to reclaim ephemeral-storage
Normal   NodeHasDiskPressure ...
Normal   NodeHasNoDiskPressure ...
```

즉, **ephemeral-storage** 가 임계치 아래로 내려가 kubelet이 회수를 시도하지만, 근본 원인이 남아 있어 **DiskPressure ↔ NoDiskPressure 상태가 계속 흔들리는 상황**이었다.

---

## 2) 원인 파악

### 2-1) 노드 전체 용량/가용량 확인

```bash
df -h /
df -ih /
```

#### ✅ 출력 (worker1, 한 시점)

```text
Filesystem           Size  Used Avail Use% Mounted on
/dev/mapper/rl-root   21G   18G  3.1G  85% /
Filesystem          Inodes IUsed IFree IUse% Mounted on
/dev/mapper/rl-root   6.5M  294K  6.2M    5% /
```

- 디스크 사용률이 **85%** 까지 올라가 있었고, eviction이 발생할 만한 수준으로 가용 공간이 줄어든 상태였다.
- **inode 사용률은 5% 수준**이라서, “파일 개수 한도 부족” 문제가 아니라 **순수 용량 부족** 문제로 판단했다.

### 2-2) 어떤 디렉토리가 용량을 차지하는지 확인

```bash
sudo du -sh /var/log /var/log/containers /var/log/pods /var/lib/containerd /var/lib/kubelet /var/lib/longhorn 2>/dev/null
```

```text
166M	/var/log
14G	/var/lib/containerd
1.4M	/var/lib/kubelet
1.1G	/var/lib/longhorn
```

- `/var/lib/containerd`가 **14G**로 압도적으로 컸다.
- 즉, **컨테이너 런타임이 보관하는 이미지/레이어/스냅샷**이 디스크 대부분을 점유하고 있다고 판단했다.

---

## 3) 1차 조치: 미사용 리소스 정리

누적된 찌꺼기를 제거하여, 즉시 디스크 압박을 완화해보았다.

```bash
# (1) Exited 컨테이너 삭제
sudo crictl ps -a | awk 'NR>1 && $5=="Exited"{print $1}' | xargs -r sudo crictl rm

# (2) NotReady(깨진) sandbox 제거
sudo crictl pods --state NotReady -q | xargs -r sudo crictl rmp

# (3) 안 쓰는 이미지/레이어 정리
sudo crictl rmi --prune

# (4) 재시작
sudo systemctl restart containerd
sudo systemctl restart kubelet
```

```text
Deleted: registry.k8s.io/pause:3.6
Deleted: docker.io/ohsepang/pipelines:0.5.5
Deleted: quay.io/argoproj/argoexec:v3.7.6
```

### ✅ 효과 확인

정리 이후 디스크 사용률이 실제로 줄어든 것을 확인했다.

- worker1 (한 시점): `/ 21G 중 18G 사용 → 85%`
- worker1 (정리 후): `/ 21G 중 13G 사용 → 61%`

미사용 이미지가 제거되며 일시적으로 디스크 여유가 생겼고, worker1의 디스크 사용률이 **85% → 61%**로 개선되었다.
하지만 이 조치는 누적된 찌꺼기를 지우는 방식이라 일시적인 완화에 가까웠다.
워크플로우가 다시 실행되자 큰 이미지 스냅샷이 재생성되면서 디스크 압박이 재발했다.

---

## 4) 2차 조치 : 근본 원인 추적

워크플로우 실행 후 디스크가 빠르게 다시 차는 이유를 찾기 위해, 용량 상위 경로를 추적했다.

```bash
sudo du -xh \
  /var/lib/containerd \
  /var/lib/kubelet \
  /var/log \
  /var/log/containers \
  /var/log/pods \
  /var/lib/longhorn \
  2>/dev/null | sort -h | tail -n 50
```

#### ✅ 출력

```text
1.1G  /var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/2967/fs/app/.venv/lib/python3.11/site-packages/tensorflow
2.0G  /var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/2967
2.0G  /var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/2967/fs
2.0G  /var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/2967/fs/app
2.0G  /var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/2967/fs/app/.venv
2.0G  /var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/2967/fs/app/.venv/lib
2.0G  /var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/2967/fs/app/.venv/lib/python3.11
2.0G  /var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/2967/fs/app/.venv/lib/python3.11/site-packages
```

### ✅ 해석

- `overlayfs/snapshots/.../fs/` 아래는 **컨테이너 실행 시점에 생성되는 overlay 스냅샷 레이어**다.
- 그 스냅샷 내부에 `tensorflow`뿐 아니라, **로컬 가상환경(.venv)이 `/app/.venv` 경로로 통째로 포함**되어 있었다.
- 그 결과 snapshot 하나가 **2.0G**까지 커지는 것을 확인했다.

즉, 현재 발생한 DiskPressure 는 **이미지 내부에 불필요한 로컬 환경(.venv) / 캐시가 포함되어 스냅샷이 비정상적으로 커지고, 워크플로우 반복 실행으로 누적되는 현상**이 핵심이었다.

---

## 5) 문제 해결 (근본 완화): 이미지 빌드 컨텍스트 슬림화

노드 디스크 증설이 가장 확실한 해결책이지만, 현재 여건 상 수행하기 어려웠다.  
따라서 **이미지 자체를 줄여서, 실행 시 생성되는 overlay snapshot 크기를 줄이는 방향**으로 대응했다.

### 5-1) `.dockerignore` 추가

앞 단계에서 **snapshot 내부에 `/app/.venv`가 GB 단위로 존재**한다는 것을 확인했다.  
이는 이미지 빌드 시점에 로컬 개발 환경의 가상환경(.venv)이 빌드 컨텍스트에 포함되어 이미지 레이어에 같이 들어갔다는 것이다.
따라서 `.venv`를 포함한 **불필요한 로컬 환경/캐시/메타 파일들을 빌드 컨텍스트에서 제외**하도록 `.dockerignore`를 추가했다.

```text
.venv
venv
__pycache__
*.pyc
.pytest_cache
.mypy_cache
.ipynb_checkpoints
.git
.DS_Store
```

### ✅ 기대 효과

- `.venv`가 이미지에 들어가지 않으면, 실행 시 overlay snapshot에 `/app/.venv/...` 같은 **GB 단위 경로가 생기지 않는다**
- 즉, 워크플로우가 반복 실행돼도 **비정상적인 누적 속도**가 줄어든다
- 결과적으로 “워크플로우 반복 실행 → 스냅샷 누적 → DiskPressure” 패턴을 **근본적으로 완화**할 수 있다

---

## 6) 결론

이번 DiskPressure는 단순히 “용량이 부족하다” 문제가 아니라,  
**Kubernetes가 노드의 로컬 디스크 임계치 기반으로 eviction까지 수행하는 운영 이슈**였다.

특히 Argo Workflow처럼 **짧게 생성/종료되는 파드가 자주 뜨는 환경**에서는,  
이미지에 불필요한 용량(.venv, 캐시 등)이 섞여 있을 경우 **containerd overlay snapshot이 빠르게 누적**되어 DiskPressure가 쉽게 재발할 수 있음을 확인했다.

---

## 7) 배운 점 & 앞으로의 개선 방향

### 배운 점

- DiskPressure는 “노드 디스크가 꽉 찼다”로 끝나지 않고, **ephemeral-storage 임계치 → Eviction → 워크로드 불안정**으로 연결되는 운영 문제다.
- 워크플로우/잡처럼 **파드 생성 빈도가 높은 워크로드**는, 이미지가 조금만 커도 **누적 속도**가 매우 빨라진다.
- 따라서 “정리(prune)만으로는 한계”가 있고, **이미지 구성 자체를 슬림하게 유지하는 습관**이 중요하다.