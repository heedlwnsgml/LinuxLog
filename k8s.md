
<img width="1024" height="572" alt="image01" src="https://github.com/user-attachments/assets/27906bc9-1d76-4109-abc4-68b782f3ecc1" />

**마스터 노드를 포함하여 클러스터의 모든 노드에는 Docker 또는 이와 동등한 기능을 지원하는 노드가 설치 되어 있어야 한다.**

[쿠버네티스 개념: 파드, 서비스, 컨트롤러 등](https://kubernetes.io/docs/concepts/)

# Kubernetes Cluster Architecture

## Master Node (Control Plane)

* 쿠버네티스(k8s) 클러스터를 관리하고, 여러 노드에 관한 정보를 저장하며, 어떤 파드가 어디로 배치될지 계획하고 노드와 컨테이너를 모니터링하는 작업을 담당한다.
* 마스터 노드는 컨트롤 플레인 컴포넌트라고 하는 일련의 구성 요소를 사용하여 위의 모든 작업을 수행한다.
* 전체 관리 시스템을 구성하는 다양한 구성 요소 자체도 컨테이너 형태로 호스팅할 수 있다.

### `kube-apiserver`[Kubernetes Control Plane 핵심 컴포넌트 정리](#kubernetes_control_plane_핵심_컴포넌트_정리)
* 클러스터 내의 모든 작업을 오케스트레이션하는 중앙 통신 허브 역할을 담당한다.
* 외부 사용자가 관리 작업을 수행하고, 클러스터 상태를 모니터링·변경하는 다양한 컨트롤러와 워커 노드(`kubelet`)가 서버와 통신할 수 있도록 쿠버네티스 API를 노출한다.

### `etcd` [etcd 기초 및 Kubernetes에서의 etcd 정리](#etcd-기초-및-kubernetes에서의-etcd-정리)
* 클러스터의 모든 상태와 설정 정보(노드, 파드, 서비스, 컨피그맵, 시크릿 등)가 들어있는 분산 고가용성 키-값 저장소이다.
* 정보를 `키 = 값` 형식으로 저장하는 데이터베이스이며, 클러스터의 핵심 데이터이므로 정기적인 백업과 보안 관리가 필수적이다.

### `kube-scheduler`
* 파드의 리소스 요구 사항, 워커 노드 용량, 스케줄링 정책(테인트 및 톨러레이션, 노드 어피니티 등)을 고려하여 파드를 어느 워커 노드에 배치할지 결정한다.
  * **테인트(Taint):** 노드에 설정해 파드의 스케줄링과 퇴거를 제어하는 제한 장치로, 일치하는 톨러레이션이 없는 파드는 해당 노드에 배치되지 못하거나 내쫓기게 된다.
  * **톨러레이션(Toleration):** 파드에 설정하여 특정 테인트가 부여된 노드에 스케줄링될 수 있도록 허용하는 규칙이다.

### `Controller-Manager` (`kube-controller-manager`)
* 클러스터의 실제 상태를 사용자가 원하는 상태(Desired State)와 지속적으로 일치시키는 여러 컨트롤러를 실행한다.
  * **Node-Controller:** 노드를 관리하며, 클러스터에 새 노드를 온보딩하거나 노드를 사용할 수 없게 되거나 파괴되는 상황을 처리한다.
  * **Replication-Controller (및 Deployment/ReplicaSet 컨트롤러):** 복제 그룹에서 원하는 수의 파드(컨테이너)가 항상 실행되도록 보장한다.
  * **기타 컨트롤러:** 서비스어카운트(ServiceAccount) 등 인증 객체 및 도메인 리소스를 관리한다.

---

## Worker Node

* 실제 애플리케이션 컨테이너를 싣고 실행하는 물리적 또는 가상 서버이며, 네트워크 통신을 처리한다.

### `kubelet`
* 각 워커 노드에서 실행되는 노드 에이전트이다.
* 노드를 클러스터에 등록하고, API 서버로부터 파드 명세를 받아 컨테이너가 정상적으로 시작되고 유지되도록 관리하며, 노드와 파드의 상태를 주기적으로 API 서버에 보고한다.

### `kube-proxy`
* 노드 내 네트워크 규칙을 관리하여 파드와 서비스 간 통신을 지원한다.
* `iptables` 또는 `IPVS`를 사용하여 서비스 로드밸런싱 및 라우팅 규칙을 구현한다.

---

## Container Runtime Engine (컨테이너 런타임)

* 애플리케이션뿐만 아니라 DNS 서비스, 네트워킹 솔루션, 컨트롤 플레인 컴포넌트 등도 컨테이너 형태로 배포할 수 있으므로 이를 실행할 소프트웨어가 필요하다.
* 컨테이너 이미지를 내려받고, 호스트 OS 커널의 격리 기능을 활용해 컨테이너를 생성·실행·관리하며 수명 주기 정보를 `kubelet`에 제공하는 핵심 소프트웨어 계층이다.
* 현대 쿠버네티스 클러스터에서는 `containerd`, `CRI-O` 같은 CRI(Container Runtime Interface) 호환 런타임을 사용한다.

---

## 핵심 구성 요소 요약

| 구성 요소 | 역할 및 책임 | 실행 위치 |
| :--- | :--- | :--- |
| **`etcd`** | 클러스터 상태 및 설정을 저장하는 분산 고가용성 키-값 저장소 | 컨트롤 플레인 (고가용성 환경에서는 별도 구성 가능) |
| **`kube-apiserver`** | 클러스터 API 프론트엔드 및 중앙 통신 허브 | 컨트롤 플레인 |
| **`kube-scheduler`** | 리소스 요구 사항과 정책을 기반으로 파드를 배치할 노드 결정 | 컨트롤 플레인 |
| **`kube-controller-manager`** | 원하는 상태와 실제 상태를 일치시키는 컨트롤러 실행 | 컨트롤 플레인 |
| **`kubelet`** | 컨테이너 실행 관리 및 노드/파드 상태 보고 | 워커 노드 |
| **`kube-proxy`** | 노드 내 서비스 네트워킹 및 로드밸런싱 규칙 구현 | 워커 노드 |
| **컨테이너 런타임** | 컨테이너 이미지 풀링 및 실행 (`containerd`, `CRI-O` 등) | 워커 노드 (및 컨테이너화된 컨트롤 플레인) |




<hr style="height: 4px; border: none; background-color: #333;">

 # etcd 기초 및 Kubernetes에서의 etcd 정리

---

## 1. etcd 기초

### 개념 및 특징
* **정의**: 단순하고 안전하며 빠르게 설계된 **분산형 키-값(Key-Value) 저장소**
* **주요 용도**: 서비스 디스커버리, 리더 선출(Leader Election), 쿠버네티스 같은 분산 시스템의 핵심 클러스터 설정 및 상태 저장
* **일관성**: Raft 합의 알고리즘을 기반으로 분산 환경에서 강력한 일관성과 신뢰성을 보장

### 데이터베이스 모델 비교

| 구분 | 스키마 | 쿼리 복잡도 | 주요 활용처 |
| :--- | :--- | :--- | :--- |
| **관계형 DB (SQL)** | 엄격한 스키마 (테이블/행/열) | 복잡함 (JOIN 등 지원) | 정형 데이터, 트랜잭션 워크로드 |
| **문서 저장소 (Document)** | 유연한 스키마 (JSON/BSON) | 중간 (문서 단위 조회) | 반정형 데이터, 스키마가 자주 변하는 앱 |
| **키-값 저장소 (Key-Value)** | 스키마 없음 (Schema-less) | 단순함 (고유 키로 즉시 조회) | 초고속 조회, 설정 저장, 서비스 디스커버리 |

### 로컬 설치 및 기본 실행
GitHub Releases에서 OS에 맞는 바이너리를 내려받아 압축을 푼 뒤 실행한다. 기본 클라이언트 수신 포트는 **2379**이다.

```bash
# 1. 바이너리 다운로드 및 압축 해제
curl -L https://github.com/etcd-io/etcd/releases/download/v3.5.0/etcd-v3.5.0-linux-amd64.tar.gz -o etcd-v3.5.0-linux-amd64.tar.gz
tar xzvf etcd-v3.5.0-linux-amd64.tar.gz

# 2. 단일 노드 테스트 실행 (운영 환경에서는 systemd, 컨테이너, 파드 형태로 실행)
./etcd
```

### `etcdctl` 기본 명령어 및 API 버전
etcd v2에서는 `set`, `rm` 등을 사용했으나, 현재 주류인 v3 이상에서는 `put`, `get`, `del`을 사용하며 트랜잭션 등 고급 기능을 지원한다.

| 작업 | 명령어 |
| :--- | :--- |
| 키-값 저장 | `./etcdctl put key1 value1` |
| 값 조회 | `./etcdctl get key1` |
| 키 삭제 | `./etcdctl del key1` |
| 버전 확인 | `./etcdctl version` |

* 환경에 따라 기본 API가 구버전으로 잡혀 있다면 `ETCDCTL_API=3` 환경 변수를 명시해 실행한다.

```bash
ETCDCTL_API=3 ./etcdctl put key1 value1
```

---

## 2. Kubernetes에서의 etcd

### 쿠버네티스 내 역할
* **단일 진실 공급원(Single Source of Truth)**: 노드, 파드, 레플리카셋, 디플로이먼트, 컨피그맵, 시크릿, 서비스어카운트, RBAC(Role/RoleBinding) 등 클러스터의 모든 희망 상태와 현재 상태를 저장한다.
* **동작 방식**: `kube-apiserver`가 2379 포트로 etcd와 통신하며 데이터를 읽고 쓴다. 클러스터 변경 작업은 `kube-apiserver`가 etcd에 쓰기를 완료하고 응답을 받아야 비로소 확정된다.
* **저장 경로**: 쿠버네티스의 모든 리소스 데이터는 etcd 내부의 `/registry` 루트 키 아래에 저장된다.

### 배포 방식 비교

| 배포 방식 | 설명 | 적합한 환경 |
| :--- | :--- | :--- |
| **수동 설치 (From Scratch)** | 컨트롤 플레인 노드에 바이너리를 직접 설치하고, TLS 인증서와 systemd 서비스, 피어 구성을 수동으로 설정 | 세밀한 설정과 배치를 직접 제어해야 하는 운영 클러스터 |
| **kubeadm 기반** | `kubeadm`이 컨트롤 플레인 노드에 매니페스트를 생성해 `kube-system` 네임스페이스의 스태틱 파드(Static Pod)로 자동 실행 | 테스트 랩, 빠른 클러스터 구축 및 표준 kubeadm 환경 |

### `etcdctl`로 쿠버네티스 데이터 조회
`kubeadm`으로 구성된 클러스터에서는 `kube-system` 네임스페이스의 etcd 파드 내부에서 `etcdctl`을 실행해 키 목록을 확인할 수 있다.

```bash
kubectl exec -n kube-system etcd-master -- etcdctl get "" --prefix --keys-only
```

* 실제 환경이나 TLS가 적용된 경우 `ETCDCTL_API=3`과 함께 `--endpoints`, `--cacert`, `--cert`, `--key` 옵션을 지정해야 한다.
* 운영 중인 클러스터에서는 데이터 손상을 막기 위해 읽기 전용 조회만 수행하는 것이 안전하다.

### 고가용성(HA) 및 운영 핵심 사항
* **클러스터 구성 및 쿼럼**: 운영 환경에서는 노드 장애에 대비해 여러 컨트롤 플레인 노드에 etcd 멤버를 분산 배치한다. 각 멤버는 `--initial-cluster` 옵션에 다른 멤버의 이름과 피어 URL을 등록해 서로를 인식하고 쿼럼(Quorum)을 유지한다.
* **포트 구분**:
  * **2379**: 클라이언트 통신용 (`--listen-client-urls`, `--advertise-client-urls`)
  * **2380**: etcd 멤버 간 피어 통신용 (`--listen-peer-urls`, `--initial-advertise-peer-urls`)
* **보안 및 백업**: 클라이언트 및 피어 통신 모두에 TLS 인증서(`--client-cert-auth`, `--peer-client-cert-auth`)를 적용해야 한다. etcd 데이터가 손실되거나 손상되면 클러스터 복구가 불가능하므로, 정기적인 외부 스냅샷 백업과 복구 절차 검증이 필수적이다.

<hr style="height: 4px; border: none; background-color: #333;">





<hr style="height: 4px; border: none; background-color: #333;">

# Kubernetes Control Plane 핵심 컴포넌트 정리

`kube-apiserver`, `kube-controller-manager`, `kube-scheduler`의 역할, 동작 흐름, 주요 설정 옵션 및 확인 방법을 정리한 문서입니다.

---

## 1. kube-apiserver

### 개요 및 역할
* 쿠버네티스 컨트롤 플레인의 **중앙 API 엔드포인트**이자 핵심 관리 컴포넌트입니다.
* `kubectl`, 컨트롤러, 스케줄러, `kubelet` 등 모든 클라이언트와 컴포넌트는 `kube-apiserver`를 통해 통신합니다.
* 일반적인 구성에서 **`etcd`와 직접 통신하는 유일한 컴포넌트**입니다. (외부 도구로 `etcd`에 직접 접근하면 인가 및 어드미션 검증을 우회해 클러스터 상태가 불일치하거나 보안상 위험해질 수 있습니다.)
* 요청에 대한 **인증(Authentication), 인가(Authorization), 유효성 검증(Validation), 어드미션 제어(Admission Control)**를 수행하고 클러스터 상태를 `etcd`에 저장합니다.

### Pod 생성 처리 흐름
1. 클라이언트(`kubectl` 또는 REST API)가 `kube-apiserver`에 Pod 생성을 요청합니다.
2. `kube-apiserver`가 요청을 인증·검증한 뒤 노드가 할당되지 않은 상태의 Pod 오브젝트를 `etcd`에 생성합니다.
3. `kube-scheduler`가 API 서버를 감시하다 노드가 없는 새 Pod를 감지하고, 적합한 노드를 선택해 `spec.nodeName`을 업데이트합니다.
4. `kube-apiserver`가 할당된 노드 정보를 `etcd`에 반영합니다.
5. 해당 노드의 `kubelet`이 API 서버를 통해 Pod 명세를 확인하고, 컨테이너 런타임에 요청해 Pod를 생성합니다.
6. `kubelet`이 Pod 상태를 API 서버에 보고하고, `kube-apiserver`가 최종 상태를 `etcd`에 저장합니다.

### 직접 API 호출 예시
`kubectl`을 거치지 않고 HTTPS와 인증서/토큰을 사용해 직접 REST API를 호출할 수 있습니다.
```bash
curl -k -H "Content-Type: application/json" -X POST \
  https://127.0.0.1:6443/api/v1/namespaces/default/pods \
  -d @pod.json
```
* 대부분의 `kube-apiserver` 플래그는 컨트롤 플레인 통신 보안을 위한 SSL/TLS 인증서 파일(CA, 서버 인증서/키, 클라이언트 인증서 등)을 참조합니다.

### 주요 플래그 요약

| 플래그 | 용도 | 예시 |
| :--- | :--- | :--- |
| `--etcd-servers` | `etcd` 엔드포인트 지정 | `--etcd-servers=https://127.0.0.1:2379` |
| `--client-ca-file` | 클라이언트 인증서 검증용 CA | `--client-ca-file=/var/lib/kubernetes/ca.pem` |
| `--kubelet-certificate-authority` | `kubelet` TLS 검증용 CA | `--kubelet-certificate-authority=/var/lib/kubernetes/ca.pem` |
| `--kubelet-client-certificate` / `--kubelet-client-key` | API 서버가 `kubelet`에 인증할 때 사용하는 인증서/키 | `--kubelet-client-certificate=/var/lib/kubernetes/kubernetes.pem` |
| `--authorization-mode` | 인가 플러그인 설정 | `--authorization-mode=Node,RBAC` |
| `--enable-admission-plugins` | 활성화할 어드미션 컨트롤러 목록 | `--enable-admission-plugins=NamespaceLifecycle,ResourceQuota,...` |
| `--service-cluster-ip-range` | ClusterIP 서비스에 사용할 CIDR | `--service-cluster-ip-range=10.32.0.0/24` |

> **참고**: `--apiserver-count`, `--enable-swagger-ui` 등 일부 플래그는 최신 쿠버네티스 버전에서 지원 중단(deprecated)될 수 있으므로 사용 중인 버전의 공식 문서를 확인해야 합니다.

### 설치 및 실행 옵션 확인 방법
* **수동 설치(Hard Way)**: 쿠버네티스 릴리스에서 바이너리를 내려받아 `systemd` 서비스로 구성합니다.
  ```bash
  wget https://storage.googleapis.com/kubernetes-release/release/vX.Y.Z/bin/linux/amd64/kube-apiserver
  ```
* **실행 중인 옵션 확인**:

| 설치 방식 | 확인 경로 및 명령어 |
| :--- | :--- |
| `kubeadm` (Static Pod) | `/etc/kubernetes/manifests/kube-apiserver.yaml` (`kubectl get pods -n kube-system`으로 파드 확인) |
| `systemd` 서비스 | `/etc/systemd/system/kube-apiserver.service` |
| 공통 (실행 프로세스) | `ps aux \| grep kube-apiserver` |

---

## 2. kube-controller-manager

### 개요 및 역할
* 쿠버네티스의 **제어 루프(Control Loop)**를 구현하는 여러 컨트롤러를 단일 바이너리/프로세스로 묶어 실행하는 컴포넌트입니다.
* 각 컨트롤러는 API 서버를 통해 리소스의 현재 상태를 지속적으로 감시(Watch)하고, 선언된 희망 상태(Desired State)와 다를 경우 복구 작업(Reconcile)을 수행합니다.

### 주요 컨트롤러 예시
* **Node Controller**: 노드의 상태를 모니터링하고 장애 시 워크로드를 유지합니다.
  * 노드 상태를 주기적으로 확인하고, 하트비트가 끊기면 유예 기간 후 `NotReady`(도달 불가) 상태로 표시합니다.
  * 이후 축출 제한 시간이 지나면 해당 노드의 Pod를 축출하고, 컨트롤러(ReplicaSet/Deployment)가 관리하는 Pod는 다른 노드에 재생성합니다.
* **ReplicationController / ReplicaSet**: 지정된 수의 Pod 복제본이 항상 실행되도록 유지하며, 장애나 삭제 시 대체 Pod를 생성합니다.
* **기타**: Deployment, PV Binder, Job, Namespace, ServiceAccount, StatefulSet 등 다수의 컨트롤러가 포함됩니다.

### Node Controller 기본 시간 설정 플래그

| 플래그 | 기본값 | 설명 |
| :--- | :--- | :--- |
| `--node-monitor-period` | `5s` | 노드 상태 확인 주기 |
| `--node-monitor-grace-period` | `40s` | 응답 없는 노드를 도달 불가로 표시하기 전 유예 시간 |
| `--pod-eviction-timeout` | `5m` | 도달 불가 노드의 Pod를 축출하기 전 대기 시간 |

### 실행할 컨트롤러 제어 (`--controllers`)
* 기본값은 `[*]`이며 기본 활성화 대상 컨트롤러를 모두 실행합니다.
* 특정 컨트롤러를 활성화하려면 이름을 지정(예: `replicaset`)하고, 비활성화하려면 앞에 `-`를 붙입니다(예: `-replicaset`).
* 기본 비활성화 컨트롤러: `bootstrapsigner`, `tokencleaner`

### 설치 및 실행 옵션 확인 방법
* **수동 설치**: 릴리스에서 `kube-controller-manager` 바이너리를 내려받아 `systemd` 서비스로 실행합니다.
* **kubeadm (Static Pod)**: `/etc/kubernetes/manifests/kube-controller-manager.yaml`
* **systemd 서비스**: `/etc/systemd/system/kube-controller-manager.service`
* **실행 프로세스**: `ps aux | grep kube-controller-manager`

---

## 3. kube-scheduler

### 개요 및 역할
* 아직 노드가 할당되지 않은(Unscheduled) Pod를 실행할 **최적의 노드를 결정**하는 컴포넌트입니다.
* 배치 결정과 바인딩(Binding) API 호출만 담당하며, 실제로 노드에 컨테이너를 생성하고 실행하는 것은 해당 노드의 `kubelet`입니다.

### 스케줄러가 필요한 이유

| 활용 사례 | 스케줄러의 역할 | 예시 |
| :--- | :--- | :--- |
| 리소스 용량 보장 | 노드의 가용 CPU/메모리 확인 | CPU 2를 요청하는 Pod는 가용 CPU가 1인 노드에 배치하지 않음 |
| 전용 워크로드 배치 | 특정 라벨을 가진 노드에 워크로드 할당 | GPU 작업을 `gpu=true` 라벨이 붙은 노드에 배치 |
| 제약 조건 및 정책 준수 | Taints/Tolerations, NodeSelector, Affinity 적용 | 민감한 Pod 분리 배치 또는 데이터 인접 노드에 배치 |

### Pod 스케줄링 3단계 워크플로우
1. **필터링 (Filtering / Predicate)**: Pod의 필수 조건(리소스 요청량, `nodeSelector`, `nodeAffinity`, `taints`/`tolerations`, 토폴로지 제약 등)을 충족하지 못하는 노드를 제외합니다.
2. **점수 매기기 (Scoring / Prioritization)**: 필터링을 통과한 후보 노드들에 우선순위 함수를 적용해 점수를 산정합니다. (예: 배치 후 남는 여유 리소스, Pod 균등 분산, 소프트 Affinity, 데이터 지역성 등)
   * *예시*: 10 CPU를 요청하는 Pod가 있을 때, 10 CPU를 제공할 수 없는 노드는 필터링으로 제외됩니다. 남은 후보 중 배치 후 여유 CPU가 6개 남는 노드가 2개 남는 노드보다 더 높은 점수를 받습니다.
3. **바인딩 (Binding)**: 최종 점수가 가장 높은 노드를 선택해 API 서버에 바인딩을 요청합니다. 이후 해당 노드의 `kubelet`이 Pod를 생성합니다.

### 스케줄링 확장 및 커스터마이징
* 설정 파일(`--config=/etc/kubernetes/config/kube-scheduler.yaml`)을 통해 플러그인과 스케줄링 동작을 조정할 수 있습니다.
* 별도의 커스텀 스케줄러를 실행하고, Pod 명세의 `spec.schedulerName` 필드로 지정해 사용할 수 있습니다.
* 리소스 `requests`/`limits`, `taints`/`tolerations`, `nodeSelector`, `nodeAffinity`, `podAffinity`/`podAntiAffinity` 설정으로 배치를 세밀하게 제어할 수 있습니다.

### 설치 및 실행 옵션 확인 방법
* **수동 설치**: `kube-scheduler` 바이너리를 내려받아 `/usr/local/bin/`에 배치한 뒤 `systemd` 서비스로 실행합니다.
* **kubeadm (Static Pod)**: `/etc/kubernetes/manifests/kube-scheduler.yaml`
* **실행 프로세스**: `ps aux | grep kube-scheduler`

<hr style="height: 4px; border: none; background-color: #333;">
