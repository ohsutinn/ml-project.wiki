# Mac M2 환경에서 TFDV 설치/실행 실패 → x86_64 전용 노드로 분리

---

## 1) 문제

### 환경
```
chip: Apple M2
memory: 16GB
macOS: Sequoia 15.5
```

### 1-1. Mac M2(Python 3.11 venv)에서 `pip install` 자체가 실패
```
pip install tensorflow-data-validation
```

```
ERROR: Could not find a version that satisfies the requirement tensorflow-data-validation (from versions: none)
ERROR: No matching distribution found for tensorflow-data-validation
```

→ 현재 **OS/아키텍처(arm64) + Python 버전 조합에 맞는 배포본(wheel)이 없어서 설치가 막히는 상황**으로 보였다.

---

### 1-2. Docker에서도 동일 증상
```
docker run -it python:3.11 bash
pip install tensorflow-data-validation
```

```
ERROR: Could not find a version that satisfies the requirement tensorflow-data-validation (from versions: none)
ERROR: No matching distribution found for tensorflow-data-validation
```

→ 단순히 “Mac이라서”가 아니라, **해당 조합에서 설치 가능한 배포본이 인덱스에서 잡히지 않는 문제**에 가깝다고 판단했다.

---

### 1-3. nightly 인덱스도 동일 실패
```
export TFX_DEPENDENCY_SELECTOR=NIGHTLY
pip install --extra-index-url https://pypi-nightly.tensorflow.org/simple tensorflow-data-validation
```

```
Looking in indexes: https://pypi.org/simple, https://pypi-nightly.tensorflow.org/simple
ERROR: Could not find a version that satisfies the requirement tensorflow-data-validation (from versions: none)
ERROR: No matching distribution found for tensorflow-data-validation
```

---

## 2) 시도

> 접근 방향: “pip 설치가 안 되면 → 소스 빌드 또는 Docker로 wheel을 만들자”

---

### 시도 1) Mac에서 소스 빌드로 wheel 생성 시도(bdist_wheel)
```
git clone https://github.com/tensorflow/data-validation.git
cd data-validation
python3.11 setup.py bdist_wheel
```

```
ERROR: ... Compiling zutil.c [for tool] failed ...
/Library/Developer/CommandLineTools/.../usr/include/_stdio.h:318:7: error: expected identifier or '('
...
external/zlib/zutil.h:147:33: note: expanded from macro 'fdopen'
#        define fdopen(fd,mode) NULL /* No fdopen() */
...
FAILED: Build did NOT complete successfully
subprocess.CalledProcessError: Command '[... bazel ... //tensorflow_data_validation:move_generated_files]' returned non-zero exit status 1.
```

→ Mac 환경에서 **툴체인/헤더/외부 의존성(zlib 등) 충돌로 보이는 빌드 에러**가 발생했고, wheel 생성까지 가지 못했다.

---

### 시도 2) 공식 문서의 manylinux wheel 빌드(Docker) 시도
```
docker compose build manylinux2010
```

```
E: Unable to locate package python3.10-distutils
E: Unable to locate package python3.11-distutils
E: Unable to locate package python3.11
E: Unable to locate package python3.11-venv
E: Unable to locate package python3.11-dev
failed to solve: process ... did not complete successfully: exit code: 100
```

→ 문서의 manylinux2010 빌드 스크립트가 **현재 base image/apt repo와 맞지 않아 그대로는 진행 불가**였다.

---

### 시도 3) amd64 강제 빌드로 우회 시도(`--platform=linux/amd64`)
```
FROM --platform=linux/amd64 python:3.11-slim

RUN pip install --upgrade pip \
    && pip install tensorflow-data-validation

WORKDIR /work
```

```
Failed to build pyfarmhash
...
error: command 'g++' failed: No such file or directory
...
ERROR: failed to solve: process "/bin/sh -c pip install --upgrade pip     && pip install tensorflow-data-validation" did not complete successfully: exit code: 1
```

→ TFDV 설치 과정에서 apache-beam 등 의존성이 따라오며 native 빌드가 발생했고,  
그중 `pyfarmhash` 빌드에 필요한 **g++(build-essential)가 없어서** 컨테이너 빌드 단계에서 막혔다.

---

## 3) 추가 근거 (커뮤니티 이슈 확인)

설치 문제를 단순 “내 로컬 설정 문제”로 보기보다, **ARM(M1/M2)에서 TFDV 설치가 계속 실패한다는 이슈가 지속적으로 보고**되고 있었다.

### 관련 이슈

- [Missing support for M1 Mac](https://github.com/tensorflow/data-validation/issues/205)
- [Installation of tensorflow data validation still failing for mac m2 chips?](https://github.com/tensorflow/data-validation/issues/252)
- [M1 Apple machine support](https://github.com/tensorflow/tfx/issues/5804)

위 이슈들을 확인해보니 내가 겪은 문제는 **개인 환경의 우연한 오류라기보다, ARM 계열에서 배포/빌드/호환이 매끄럽지 않은 상태가 지속되는 이슈**로 보였다.  
최근 이슈 내용을 확인해보면 apple silicon 에 대한 지원 계획은 여전히 없어 보인다.

---

## 4) 해결 (Solution)

### 핵심 결론
ARM 환경에서 TFDV를 억지로 해결하려고 계속 시간을 쓰기보다,  
**TFDV만이라도 안정적으로 동작하는 x86_64 환경에 격리하는 게 가장 빠르고 확실**하다고 판단했다.

### 적용한 해결책
1) `Rocky-9.6-x86_64-minimal.iso`로 VM을 새로 생성  
2) 해당 VM을 Kubernetes 워커 노드로 조인  
3) 해당 노드를 **TFDV 전용 노드로 라벨링**  
4) TFDV 서버 Deployment에 **nodeSelector**를 달아서  
   **TFDV는 무조건 x86_64 노드에서만 실행**되게 고정

---

## 5) 구현 (예시)

### 5-1) TFDV 전용 노드 라벨링
```
kubectl label node <x86-node-name> tfdv-node=true
```

### 5-2) TFDV 서버에 nodeSelector 적용
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: tfdv-server

...
    spec:
      nodeSelector:
        tfdv-node: "true"

...

```

---

## 6) 결과

- TFDV 요청/검증 단계가 **x86_64 노드에서 정상 수행**
- 전처리 → 검증 → 학습(HPO) → 평가 → 등록 파이프라인이 다시 이어짐
- ARM 환경에서는 다른 컴포넌트(API/MLflow/MinIO/Postgres)는 계속 운영하면서,  
  문제 컴포넌트(TFDV)만 **전용 노드로 분리**해 전체 안정성을 확보했다.

---

## 7) 배운 점

- 설치 이슈를 단순 설정 문제로만 보지 않고, 공식/커뮤니티 이슈 트래킹을 통해 플랫폼 지원 범위와 제약을 확인하는 과정이 중요하다는 걸 배웠다.
- Kubernetes에서는 nodeSelector 같은 기능을 활용하면  
  “특정 워크로드를 특정 노드에서만 실행”시키는 식으로 **현실적인 우회/격리 전략**을 만들 수 있다.