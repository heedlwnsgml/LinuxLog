
<img width="1024" height="572" alt="image01" src="https://github.com/user-attachments/assets/27906bc9-1d76-4109-abc4-68b782f3ecc1" />

**마스터 노드를 포함하여 클러스터의 모든 노드에는 Docker 또는 이와 동등한 기능을 지원하는 노드가 설치 되어 있어야 한다.**

[쿠버네티스 개념: 파드, 서비스, 컨트롤러 등](https://kubernetes.io/docs/concepts/)

# Kubernetes Cluster Architecture

## Master Node (Control Plane)

* 쿠버네티스(k8s) 클러스터를 관리하고, 여러 노드에 관한 정보를 저장하며, 어떤 파드가 어디로 배치될지 계획하고 노드와 컨테이너를 모니터링하는 작업을 담당한다.
* 마스터 노드는 컨트롤 플레인 컴포넌트라고 하는 일련의 구성 요소를 사용하여 위의 모든 작업을 수행한다.
* 전체 관리 시스템을 구성하는 다양한 구성 요소 자체도 컨테이너 형태로 호스팅할 수 있다.

### `kube-apiserver`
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


