## 1) 문제 발생

Argo Workflow(학습/HPO 파드) 실행 중, W&B 로그가 아래처럼 반복되며 실험 로깅이 진행되지 않았다

```bash
wandb: Network error (ConnectionError), entering retry loop.
```

즉, W&B 서버(api.wandb.ai)로 통신이 실패하며 재시도 루프에 진입하는 현상이 지속 발생했다.

---

## 2) 원인 파악

W&B는 HTTPS 요청 전에 api.wandb.ai 도메인을 IP로 해석해야 한다.
따라서 먼저 DNS 문제인지 / 네트워크 라우팅 문제인지를 분리해서 확인했다.

### 2-1) 노드 레벨에서 외부 도메인 확인

```bash
ping -c 3 api.wandb.ai
```

#### ✅ 출력

```text
PING api.wandb.ai (35.186.228.49) 56(84) bytes of data.
64 bytes from ... (35.186.228.49): icmp_seq=1 ttl=115 time=37.9 ms
64 bytes from ... (35.186.228.49): icmp_seq=2 ttl=115 time=38.8 ms
64 bytes from ... (35.186.228.49): icmp_seq=3 ttl=115 time=39.0 ms
```

- 노드에서는 api.wandb.ai → 35.186.228.49로 정상 해석 및 통신 가능했다.
- 즉, “클러스터 자체가 인터넷이 안 된다” 류의 문제는 가능성이 낮아졌다.

### 2-2) CoreDNS 상태 확인

Pod 내부 DNS는 일반적으로 CoreDNS를 통해 수행된다.
따라서 CoreDNS가 정상 동작 중인지 확인했다.

```bash
kubectl -n kube-system get pods -l k8s-app=kube-dns
```
#### ✅ 출력

```text
coredns-...   1/1   Running
coredns-...   1/1   Running
```

Pod는 Running 상태였으나, 외부 도메인 해석 경로에 문제가 있을 수 있으므로 로그를 확인했다.

```bash
kubectl -n kube-system logs deploy/coredns
```

#### ✅ 핵심로그

```bash
[ERROR] plugin/errors: ... api.wandb.ai. AAAA: dial udp [fe80::...%enp0s1]:53: connect: invalid argument
[ERROR] plugin/errors: ... api.wandb.ai. A: dial udp [fe80::...%enp0s1]:53: connect: invalid argument
```

위 로그를 보면 CoreDNS가 api.wandb.ai 질의(A/AAAA)를 처리하려고 했지만 업스트림 DNS 서버로 질의를 보내는 단계에서 
fe80::...%enp0s1 주소로 UDP 53 연결 시도 → invalid argument로 실패했다는 것을 알 수 있다.

즉, Pod 에서 외부 도메인을 해석하려면
- Pod → CoreDNS
- CoreDNS → 업스트림 DNS
- 업스트림 DNS가 api.wandb.ai의 IP를 찾아 응답
- CoreDNS가 Pod에 전달

이 흐름이 되어야 하는데, CoreDNS → 업스트림 DNS 단계에서 업스트림 주소가 비정상이라 실패하고 있었다.


### 2-3) 업스트림 DNS 주소가 왜 fe80::...%enp0s1 ?

> fe80::/10은 IPv6 링크-로컬 주소 대역이며, ...%enp0s1는 “해당 인터페이스 스코프”가 붙은 형태다.
출처: https://ikcoo.tistory.com/120

링크 로컬 주소는 이름이 뜻하는 그대로 해당 '링크'에서만 사용되는 주소이며, Router 를 통과하지 않는 내부 network 에서 서로 통신하기 위해 사용된다고 한다.
그러니까 외부 인터넷으로 나갈 수 없는 것이고, 이에 업스트림 DNS 단계에서 에러가 발생한 것이다.

```bash
nmcli device status
```

#### ✅ 출력
```text
DEVICE   TYPE      STATE      CONNECTION
enp0s1   ethernet  connected  enp0s1
...
```

- 현재 노드의 주 네트워크 연결 프로파일이 enp0s1임을 확인했다.
- 결론적으로, 이 연결에서 DHCP/RA로 받은 DNS 설정에 IPv6 링크-로컬 DNS가 섞여 들어왔고,
- CoreDNS가 이를 업스트림으로 사용하려다 실패한 것으로 판단했다.

그렇다면 왜 DNS 서버 주소가 저런 형태로 들어왔을까.
최초에 Rocky Linux를 설치할 때 네트워크 설정을 보면 IPv4만 수동으로 설정했다.

```
네트워크 및 호스트 이름
    - 호스트 이름(H) : k8s-worker1 입력 후 [적용(A)] 클릭
    - 이더넷(enp0s1) : [설정(C)..] 클릭
       1) [IPv4 설정] 탭 클릭
       2) Method : 수동
       3) 주소 : [Add] 클릭 후 -> 주소(192.168.56.31), 넷마스크(255.255.255.0), 게이트웨이(192.168.56.1)
    - [완료(D)] 클릭
```

위와 같은 흐름으로 설정했었고, 따로 IPv6 를 만진적은 없었다.
이에 IPv4 는 직접 지정했지만, IPv6 는 기본값으로 남아 있었을 가능성이 높다.
이 상태에서 NetworkManager 가 IPv6 쪽 DNS 정보를 함께 반영하면서, 업스트림 DNS 서버 주소가 fe80::...%enp0s1 형태로 잡혔고, CoreDNS가 그 주소로 외부 DNS 질의를 시도하다 실패하면서 외부 도메인 해석 문제가 발생한 것으로 보인다.

---

## 3) 해결

위와 같은 흐름을 가지면서, 근본 원인은 “Pod가 CoreDNS로 DNS 질의를 보내는 것”이 아니라, CoreDNS가 외부 도메인을 위해 업스트림 DNS로 질의할 때 사용하는 DNS 서버 주소가 잘못됐다는 것을 파악했다.

따라서 해결 방향성을

1. 노드의 DNS 서버를 정상적인 IPv4 DNS(8.8.8.8 / 1.1.1.1) 로 고정
2. DHCP가 자동으로 DNS를 다시 덮어쓰지 못하도록 차단
3. IPv6 DNS를 사용하지 않도록 설정

이와 같이 잡았다.

### 3-1) IPv4 DNS 를 수동으로 고정

enp0s1 연결 프로파일에 구글/클라우드플레어 DNS를 설정했다.

```bash
CONN="enp0s1"
nmcli connection modify "$CONN" ipv4.dns "8.8.8.8 1.1.1.1"
```

### 3-2) DHCP가 DNS를 자동 설정하지 못하도록 차단

DHCP가 내려주는 DNS를 무시하도록 설정하여, 추후 재부팅/재연결 시 DNS가 다시 꼬이지 않게 했다.

```bash
nmcli connection modify "$CONN" ipv4.ignore-auto-dns yes
```

### 3-3) IPv6 DNS 사용 비활성화

현재 환경에서 IPv6 사용이 필수 요건이 아니므로, 문제 재발 방지를 위해 IPv6를 사용하지 않도록 설정했다.

```bash
nmcli connection modify "$CONN" ipv6.method ignore
```

### 3-4) 네트워크 재적용 및 /etc/resolv.conf 확인

```bash
systemctl restart NetworkManager
cat /etc/resolv.conf
```
```text
nameserver 8.8.8.8
nameserver 1.1.1.1
```

### 3-5) CoreDNS 재시작

```bash
kubectl -n kube-system rollout restart deploy/coredns
kubectl -n kube-system get pods -l k8s-app=kube-dns
```
---

## 4) 결론

이번 장애는 W&B 서비스 자체의 문제가 아니라, 클러스터 DNS 경로(CoreDNS → 업스트림 DNS) 에서 발생한 이슈였다.

Pod는 외부 도메인(api.wandb.ai)을 해석할 때 CoreDNS를 거치는데, 당시 CoreDNS가 업스트림 DNS로 질의하려는 과정에서 IPv6 링크-로컬 주소(fe80::…%enp0s1)를 업스트림 DNS 서버로 사용하고 있었다. 이 주소는 CoreDNS 환경에서 정상적으로 사용되지 않아 dial udp ... invalid argument 오류가 발생했고, 그 결과 Pod 내부에서 외부 도메인 해석이 실패하면서 W&B 연결 재시도 루프가 지속되었다.

해결을 위해 노드 네트워크 설정에서 DNS를 신뢰할 수 있는 IPv4(8.8.8.8/1.1.1.1)로 고정하고, DHCP가 DNS 설정을 다시 덮어쓰지 못하도록 auto DNS를 차단했으며, 재발 가능성이 있는 IPv6 DNS 경로는 사용하지 않도록 비활성화했다. 이후 CoreDNS를 롤링 재시작하여 변경 사항이 반영되면서, Pod에서 외부 도메인 해석이 정상화되어 W&B 통신 문제도 함께 해소되었다.

---

## 5) 배운 점

이번 이슈를 통해 Pod에서 외부 도메인을 해석하는 흐름이 Pod → CoreDNS → 업스트림 DNS로 이어진다는 것을 알게되었다. 또한 CoreDNS는 클러스터 내부 서비스만 처리하는 것이 아니라, 외부 도메인 질의는 업스트림 DNS로 포워딩해 결과를 다시 Pod에 전달한다는 점도 이해하게 되었다. 마지막으로 fe80::/10과 같은 IPv6 링크-로컬 주소는 로컬 링크에서만 유효하기 때문에, 업스트림 DNS 주소가 이런 형태로 잡히면 CoreDNS가 외부 도메인을 정상적으로 해석하지 못해 장애로 이어질 수 있다는 것을 체감했다.
