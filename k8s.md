Replicas 부터 시작

# Kubernetes 핵심 아키텍처 및 기초 정리

<img width="1024" height="572" alt="Kubernetes Cluster Architecture" src="https://github.com/user-attachments/assets/27906bc9-1d76-4109-abc4-68b782f3ecc1" />

> **전제 조건:** 마스터 노드를 포함하여 클러스터의 모든 노드에는 `containerd`, `CRI-O` 등 CRI(Container Runtime Interface)를 지원하는 컨테이너 런타임이 설치되어 있어야 한다.
>
> **공식 문서:** [쿠버네티스 개념: 파드, 서비스, 컨트롤러 등](https://kubernetes.io/docs/concepts/)

## 목차
1. [Kubernetes 클러스터 아키텍처](#1-kubernetes-클러스터-아키텍처)
2. [etcd 기초 및 Kubernetes에서의 활용](#2-etcd-기초-및-kubernetes에서의-활용)
3. [Control Plane 핵심 컴포넌트 상세](#3-control-plane-핵심-컴포넌트-상세)
4. [Pods 기초 및 YAML 실습](#4-pods-기초-및-yaml-실습)
5. [실습 테스트(Practice Test) 가이드](#5-실습-테스트practice-test-가이드)

---

## 1. Kubernetes 클러스터 아키텍처

### 1.1 Master Node (Control Plane)
클러스터를 관리하고 노드 정보를 저장하며, 파드 배치 계획 및 노드·컨테이너 모니터링을 담당한다. 이를 구성하는 컨트롤 플레인 컴포넌트 자체도 컨테이너 형태로 호스팅할 수 있다.

* **`kube-apiserver`** ([상세 보기](#31-kube-apiserver))
  * 클러스터 내 모든 작업을 오케스트레이션하는 중앙 통신 허브이다.
  * 외부 사용자, 컨트롤러, 워커 노드(`kubelet`)가 클러스터와 통신할 수 있도록 쿠버네티스 API를 노출한다.
* **`etcd`** ([상세 보기](#2-etcd-기초-및-kubernetes에서의-활용))
  * 클러스터의 모든 상태와 설정 정보(노드, 파드, 서비스, 컨피그맵, 시크릿 등)를 `키 = 값` 형식으로 저장하는 분산 고가용성 키-값 저장소이다.
* **`kube-scheduler`** ([상세 보기](#33-kube-scheduler))
  * 파드의 리소스 요구 사항, 워커 노드 용량, 스케줄링 정책(테인트/톨러레이션, 노드 어피니티 등)을 고려해 파드를 배치할 워커 노드를 결정한다.
  * **테인트(Taint):** 노드에 설정하는 제한 장치로, 일치하는 톨러레이션이 없는 파드의 스케줄링을 막거나 기존 파드를 퇴거시킨다.
  * **톨러레이션(Toleration):** 파드에 설정하여 특정 테인트가 부여된 노드에 스케줄링될 수 있도록 허용하는 규칙이다.
* **`kube-controller-manager`** ([상세 보기](#32-kube-controller-manager))
  * 클러스터의 실제 상태를 사용자가 선언한 희망 상태(Desired State)와 지속적으로 일치시키는 여러 컨트롤러를 실행한다.
  * 주요 컨트롤러: Node Controller(노드 온보딩 및 장애 처리), ReplicationController/ReplicaSet/Deployment(파드 복제본 수 유지), ServiceAccount 등.

### 1.2 Worker Node
실제 애플리케이션 컨테이너를 실행하는 물리적 또는 가상 서버이며 네트워크 통신을 처리한다.

* **`kubelet`**: 각 워커 노드에서 실행되는 에이전트이다. 노드를 클러스터에 등록하고 API 서버로부터 파드 명세를 받아 컨테이너가 정상 실행되도록 관리하며, 노드·파드 상태를 주기적으로 API 서버에 보고한다.
* **`kube-proxy`**: 노드 내 네트워크 규칙(`iptables` 또는 `IPVS`)을 관리하여 파드와 서비스 간 통신 및 로드밸런싱을 구현한다.

### 1.3 Container Runtime Engine (컨테이너 런타임)
컨테이너 이미지를 내려받고 호스트 OS 커널의 격리 기능을 활용해 컨테이너를 생성·실행·관리하며 수명 주기 정보를 `kubelet`에 제공하는 소프트웨어 계층이다. 현대 쿠버네티스에서는 `containerd`, `CRI-O` 같은 CRI 호환 런타임을 사용한다.

### 1.4 핵심 구성 요소 요약

| 구성 요소 | 역할 및 책임 | 실행 위치 |
| :--- | :--- | :--- |
| **`etcd`** | 클러스터 상태 및 설정을 저장하는 분산 고가용성 키-값 저장소 | 컨트롤 플레인 (HA 환경에서는 외부 분리 가능) |
| **`kube-apiserver`** | 클러스터 API 프론트엔드 및 중앙 통신 허브 | 컨트롤 플레인 |
| **`kube-scheduler`** | 리소스 요구 사항과 정책을 기반으로 파드를 배치할 노드 결정 | 컨트롤 플레인 |
| **`kube-controller-manager`** | 희망 상태와 실제 상태를 일치시키는 컨트롤러 실행 | 컨트롤 플레인 |
| **`kubelet`** | 컨테이너 실행 관리 및 노드/파드 상태 보고 | 워커 노드 |
| **`kube-proxy`** | 노드 내 서비스 네트워킹 및 로드밸런싱 규칙 구현 | 워커 노드 |
| **컨테이너 런타임** | 컨테이너 이미지 풀링 및 실행 (`containerd`, `CRI-O` 등) | 워커 노드 (및 컨테이너화된 컨트롤 플레인) |

---

## 2. etcd 기초 및 Kubernetes에서의 활용

### 2.1 etcd 개요 및 데이터베이스 모델 비교
* **정의**: 단순하고 안전하며 빠르게 설계된 분산형 키-값(Key-Value) 저장소이다.
* **주요 용도**: 서비스 디스커버리, 리더 선출(Leader Election), 분산 시스템의 핵심 설정 및 상태 저장.
* **일관성**: Raft 합의 알고리즘을 기반으로 분산 환경에서 강력한 일관성과 신뢰성을 보장한다.

| 구분 | 스키마 | 쿼리 복잡도 | 주요 활용처 |
| :--- | :--- | :--- | :--- |
| **관계형 DB (SQL)** | 엄격한 스키마 (테이블/행/열) | 복잡함 (JOIN 등 지원) | 정형 데이터, 트랜잭션 워크로드 |
| **문서 저장소 (Document)** | 유연한 스키마 (JSON/BSON) | 중간 (문서 단위 조회) | 반정형 데이터, 스키마가 자주 변하는 앱 |
| **키-값 저장소 (Key-Value)** | 스키마 없음 (Schema-less) | 단순함 (고유 키로 즉시 조회) | 초고속 조회, 설정 저장, 서비스 디스커버리 |

### 2.2 로컬 설치 및 `etcdctl` 기본 명령어
GitHub Releases에서 OS에 맞는 바이너리를 내려받아 실행한다. 기본 클라이언트 수신 포트는 **2379**이다.

```bash
# 1. 바이너리 다운로드 및 압축 해제
curl -L https://github.com/etcd-io/etcd/releases/download/v3.5.0/etcd-v3.5.0-linux-amd64.tar.gz -o etcd-v3.5.0-linux-amd64.tar.gz
tar xzvf etcd-v3.5.0-linux-amd64.tar.gz

# 2. 단일 노드 테스트 실행 (운영 환경에서는 systemd, 컨테이너, 파드 형태로 실행)
./etcd
```

etcd v3 이상에서는 `put`, `get`, `del` 명령을 사용하며 트랜잭션 등 고급 기능을 지원한다. 기본 API가 구버전으로 설정된 경우 `ETCDCTL_API=3`을 명시한다.

| 작업 | 명령어 |
| :--- | :--- |
| 키-값 저장 | `ETCDCTL_API=3 ./etcdctl put key1 value1` |
| 값 조회 | `./etcdctl get key1` |
| 키 삭제 | `./etcdctl del key1` |
| 버전 확인 | `./etcdctl version` |

### 2.3 Kubernetes에서의 etcd 역할 및 배포 방식
* **단일 진실 공급원(Single Source of Truth)**: 노드, 파드, 레플리카셋, 디플로이먼트, 컨피그맵, 시크릿, 서비스어카운트, RBAC 등 모든 희망 상태와 현재 상태를 저장한다.
* **동작 방식**: `kube-apiserver`가 2379 포트로 etcd에 읽고 쓰며, etcd가 쓰기를 완료하고 응답해야 변경 작업이 확정된다.
* **저장 경로**: 모든 쿠버네티스 리소스는 `/registry` 루트 키 아래에 저장된다.

| 배포 방식 | 설명 | 적합한 환경 |
| :--- | :--- | :--- |
| **수동 설치 (From Scratch)** | 컨트롤 플레인 노드에 바이너리 직접 설치, TLS 인증서·systemd·피어 구성을 수동 설정 | 세밀한 설정과 배치를 직접 제어해야 하는 운영 클러스터 |
| **kubeadm 기반** | 컨트롤 플레인 노드에 매니페스트를 생성해 `kube-system` 네임스페이스의 Static Pod로 실행 | 테스트 랩, 빠른 클러스터 구축 및 표준 kubeadm 환경 |

### 2.4 데이터 조회 및 고가용성(HA) 운영 포인트
`kubeadm` 환경에서는 `kube-system`의 etcd 파드 내부에서 `etcdctl`을 실행해 키 목록을 조회할 수 있다. (실제 운영 환경에서는 데이터 손상을 막기 위해 읽기 전용 조회만 수행하며, TLS 적용 시 `--endpoints`, `--cacert`, `--cert`, `--key` 옵션을 함께 지정한다.)

```bash
kubectl exec -n kube-system etcd-master -- etcdctl get "" --prefix --keys-only
```

* **클러스터 구성 및 쿼럼**: 여러 컨트롤 플레인 노드에 etcd 멤버를 분산 배치하고 `--initial-cluster` 옵션에 멤버 이름과 피어 URL을 등록해 쿼럼(Quorum)을 유지한다.
* **포트 구분**: **2379**(클라이언트 통신용), **2380**(멤버 간 피어 통신용).
* **보안 및 백업**: 클라이언트·피어 통신 모두에 TLS 인증서(`--client-cert-auth`, `--peer-client-cert-auth`)를 적용하고, 데이터 손실에 대비해 정기적인 외부 스냅샷 백업 및 복구 검증을 수행한다.

---

## 3. Control Plane 핵심 컴포넌트 상세

### 3.1 `kube-apiserver`

#### 역할 및 특징
* 컨트롤 플레인의 중앙 API 엔드포인트이며, 일반적인 구성에서 **`etcd`와 직접 통신하는 유일한 컴포넌트**이다. (외부에서 `etcd`에 직접 접근하면 인가·어드미션 검증을 우회해 상태 불일치나 보안 문제를 유발할 수 있다.)
* 모든 요청에 대해 **인증(Authentication) → 인가(Authorization) → 유효성 검증(Validation) → 어드미션 제어(Admission Control)**를 수행한 뒤 `etcd`에 반영한다.

#### Pod 생성 처리 흐름
1. 클라이언트(`kubectl` 또는 REST API)가 `kube-apiserver`에 Pod 생성을 요청한다.
2. `kube-apiserver`가 요청을 인증·검증한 뒤 노드 미할당 상태의 Pod 오브젝트를 `etcd`에 생성한다.
3. `kube-scheduler`가 API 서버를 감시하다 미할당 Pod를 감지하고, 적합한 노드를 선택해 `spec.nodeName`을 업데이트한다.
4. `kube-apiserver`가 할당된 노드 정보를 `etcd`에 반영한다.
5. 해당 노드의 `kubelet`이 API 서버에서 Pod 명세를 확인하고, 컨테이너 런타임에 요청해 Pod를 생성한다.
6. `kubelet`이 Pod 상태를 API 서버에 보고하고, `kube-apiserver`가 최종 상태를 `etcd`에 저장한다.

#### 직접 API 호출 예시
```bash
# 인증서/토큰과 HTTPS를 사용해 REST API 직접 호출
curl -k -H "Content-Type: application/json" -X POST \
  https://127.0.0.1:6443/api/v1/namespaces/default/pods \
  -d @pod.json
```

#### 주요 플래그 요약

| 플래그 | 용도 | 예시 |
| :--- | :--- | :--- |
| `--etcd-servers` | `etcd` 엔드포인트 지정 | `--etcd-servers=https://127.0.0.1:2379` |
| `--client-ca-file` | 클라이언트 인증서 검증용 CA | `--client-ca-file=/var/lib/kubernetes/ca.pem` |
| `--kubelet-certificate-authority` | `kubelet` TLS 검증용 CA | `--kubelet-certificate-authority=/var/lib/kubernetes/ca.pem` |
| `--kubelet-client-certificate` / `-key` | API 서버가 `kubelet`에 인증할 인증서/키 | `--kubelet-client-certificate=/var/lib/kubernetes/kubernetes.pem` |
| `--authorization-mode` | 인가 플러그인 설정 | `--authorization-mode=Node,RBAC` |
| `--enable-admission-plugins` | 활성화할 어드미션 컨트롤러 목록 | `--enable-admission-plugins=NamespaceLifecycle,ResourceQuota,...` |
| `--service-cluster-ip-range` | ClusterIP 서비스에 사용할 CIDR | `--service-cluster-ip-range=10.32.0.0/24` |

> **참고:** `--apiserver-count`, `--enable-swagger-ui` 등 일부 플래그는 최신 버전에서 지원 중단(deprecated)될 수 있으므로 사용 중인 버전의 공식 문서를 확인한다.

---

### 3.2 `kube-controller-manager`

#### 역할 및 주요 컨트롤러
쿠버네티스의 **제어 루프(Control Loop)**를 구현하는 여러 컨트롤러를 단일 프로세스로 묶어 실행한다. 각 컨트롤러는 현재 상태를 감시(Watch)하고 희망 상태와 다르면 복구 작업(Reconcile)을 수행한다.

* **Node Controller**: 노드 상태를 주기적으로 확인하고, 하트비트가 끊기면 유예 기간 후 `NotReady`로 표시한다. 이후 축출 제한 시간이 지나면 해당 노드의 Pod를 축출해 다른 노드에 재생성(컨트롤러 관리 대상인 경우)한다.
* **ReplicationController / ReplicaSet**: 지정된 수의 Pod 복제본이 항상 실행되도록 유지한다.
* **기타**: Deployment, PV Binder, Job, Namespace, ServiceAccount, StatefulSet 등.

#### Node Controller 기본 시간 설정 플래그

| 플래그 | 기본값 | 설명 |
| :--- | :--- | :--- |
| `--node-monitor-period` | `5s` | 노드 상태 확인 주기 |
| `--node-monitor-grace-period` | `40s` | 응답 없는 노드를 도달 불가로 표시하기 전 유예 시간 |
| `--pod-eviction-timeout` | `5m` | 도달 불가 노드의 Pod를 축출하기 전 대기 시간 |

#### 컨트롤러 활성화 제어 (`--controllers`)
* 기본값은 `[*]`(기본 활성화 컨트롤러 전체 실행)이다.
* 특정 컨트롤러를 켤 때는 이름(`replicaset`), 끌 때는 `-` 접두사(`-replicaset`)를 사용한다.
* 기본 비활성화 컨트롤러: `bootstrapsigner`, `tokencleaner`.

---

### 3.3 `kube-scheduler`

#### 역할 및 필요성
노드가 할당되지 않은(Unscheduled) Pod를 실행할 **최적의 노드를 결정하고 바인딩(Binding) API를 호출**한다. 실제 컨테이너 생성은 선택된 노드의 `kubelet`이 수행한다.

| 활용 사례 | 스케줄러의 역할 | 예시 |
| :--- | :--- | :--- |
| **리소스 용량 보장** | 노드의 가용 CPU/메모리 확인 | CPU 2 요청 Pod는 가용 CPU가 1인 노드에 배치 불가 |
| **전용 워크로드 배치** | 특정 라벨을 가진 노드에 할당 | GPU 작업을 `gpu=true` 라벨 노드에 배치 |
| **제약 조건 및 정책 준수** | Taints/Tolerations, NodeSelector, Affinity 적용 | 민감한 Pod 분리 배치 또는 데이터 인접 노드 배치 |

#### Pod 스케줄링 3단계 워크플로우
1. **필터링 (Filtering / Predicate)**: 필수 조건(리소스 요청량, `nodeSelector`, `nodeAffinity`, `taints`/`tolerations`, 토폴로지 제약 등)을 충족하지 못하는 노드를 제외한다.
2. **점수 매기기 (Scoring / Prioritization)**: 남은 후보 노드에 우선순위 함수를 적용해 점수를 산정한다(여유 리소스, Pod 균등 분산, 소프트 Affinity 등).
   * *예시:* 10 CPU를 요청하는 Pod가 있을 때 10 CPU를 제공하지 못하는 노드는 제외되며, 남은 후보 중 배치 후 여유 CPU가 6개 남는 노드가 2개 남는 노드보다 높은 점수를 받는다.
3. **바인딩 (Binding)**: 최고 점수 노드를 선택해 API 서버에 바인딩을 요청한다.

#### 커스터마이징 및 확장
* `--config=/etc/kubernetes/config/kube-scheduler.yaml` 파일로 플러그인과 동작을 조정할 수 있다.
* 커스텀 스케줄러를 실행하고 Pod 명세의 `spec.schedulerName` 필드로 지정할 수 있다.

---

### 3.4 컨트롤 플레인 컴포넌트 실행 옵션 확인 방법 (공통)

| 설치 방식 | 확인 경로 및 명령어 |
| :--- | :--- |
| **kubeadm (Static Pod)** | `/etc/kubernetes/manifests/<컴포넌트명>.yaml` (`kubectl get pods -n kube-system`으로 파드 확인) |
| **systemd 서비스 (수동 설치)** | `/etc/systemd/system/<컴포넌트명>.service` |
| **실행 중인 프로세스 확인** | `ps aux \| grep <컴포넌트명>` |

---

## 4. Pods 기초 및 YAML 실습

### 4.1 Pods 개념 및 특징
* **전제 조건**: 앱이 컨테이너 이미지로 빌드되어 레지스트리(예: Docker Hub)에 업로드되어 있고, 클러스터가 정상(`Ready`) 상태여야 한다.
* **정의**: 컨테이너를 감싸 실행하는 쿠버네티스의 **최소 배포 단위(원자적 스케줄링 단위)**이자 애플리케이션의 단일 실행 인스턴스이다.
* **1 파드 1 컨테이너 패턴**: 일반적으로 파드당 메인 앱 컨테이너 1개를 배치한다.
* **동일 Pod 내 컨테이너 간 공유 자원**:
  * **네트워크 네임스페이스**: 동일 IP를 공유하며 `localhost`로 통신한다.
  * **스토리지 볼륨**: 동일한 볼륨을 마운트해 파일을 공유한다.
  * **생명주기 및 스케줄링**: 함께 생성·재시작·종료되며 같은 노드에 배치된다.

### 4.2 스케일링과 멀티 컨테이너 패턴
* **스케일링**: 부하 증가 시 기존 Pod 안에 컨테이너를 추가하는 것이 아니라 **Pod 인스턴스 자체를 복제해 확장**한다. 단일 노드 리소스가 부족하면 다른 노드에 스케줄링된다.
* **단독 Docker와의 차이**: Docker만 쓰면 확장 및 헬퍼 컨테이너 연결(`--link`, 현재 deprecated)을 수동 관리해야 하지만, 쿠버네티스는 Pod 선언만으로 스케줄링, 네트워크·볼륨 공유, 재시작 정책, 헬스 모니터링 및 생명주기 훅을 자동화한다.

#### 멀티 컨테이너 파드 활용 시나리오

| 시나리오 | 활용 사례 |
| :--- | :--- |
| **Sidecar / Adapter** | 메인 컨테이너를 보조하는 로깅 에이전트, 프록시, 어댑터, 파일 프로세서 |
| **Init Containers** | 메인 컨테이너 시작 전 반드시 완료되어야 하는 사전 초기화 작업 |
| **Paired Services** | 두 프로세스가 반드시 함께 스케줄링·재시작·확장되어야 하는 특수한 경우 |

#### `kubectl`로 빠르게 파드 생성
```bash
# 파드 생성 (외부 자동 노출 안 됨 -> 외부 접속 시 별도 Service 필요)
kubectl run nginx --image=nginx

# 파드 상태 확인 (ContainerCreating -> Running)
kubectl get pods
```

### 4.3 YAML 매니페스트 작성 및 관리 명령어

#### 최상위 필수 필드 4가지

| 필드 | 설명 | 예시 및 주의사항 |
| :--- | :--- | :--- |
| `apiVersion` | 리소스의 API 그룹 및 버전 | Pod는 `v1`, Deployment는 `apps/v1` |
| `kind` | 생성할 리소스 유형 (**대소문자 구분**) | `Pod` (`pod`, `POD` 불가) |
| `metadata` | `name`, `namespace`, `labels`, `annotations` | 딕셔너리(매핑) 형태 |
| `spec` | 리소스의 희망 상태 명세 | Pod의 경우 `containers` 리스트, `volumes` 등 |

#### 최소 Pod YAML 예시 (`pod.yaml`)
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  labels:
    app: nginx
    tier: frontend
spec:
  containers:
    - name: nginx
      image: nginx
```

#### 작성 주의사항 및 모범 사례
* **들여쓰기**: 공백 2칸을 일관되게 사용하며 탭(Tab)과 공백을 혼용하지 않는다. (`name`과 `labels`는 `metadata` 아래 동일 수준의 형제 키)
* **라벨 활용**: Deployment, Service, NetworkPolicy에서 리소스를 선택할 수 있도록 `metadata.labels`를 지정한다.
* **이미지 태그 고정 및 사설 레지스트리**: 운영 환경에서는 특정 태그(`nginx:1.23.4`)를 고정하고 취약점을 스캔한다. 사설 레지스트리는 전체 경로를 적고 `kubectl create secret docker-registry`로 생성한 시크릿을 참조한다.
* **리소스 및 사전 검증**: `requests`/`limits`를 명시하고, 적용 전 `kubectl apply --dry-run=client -f pod.yaml`이나 `kube-score`, `kubeval` 등으로 검증한다.

#### 파드 생성·조회·디버깅 명령어

| 명령어 | 용도 |
| :--- | :--- |
| `kubectl apply -f pod.yaml` | YAML 기반 생성/업데이트 (선언적, 멱등성 보장으로 권장) |
| `kubectl create -f pod.yaml` | YAML 기반 생성 (명령형, 이미 존재하면 오류 발생) |
| `kubectl get pods` | 현재 네임스페이스의 파드 목록 및 상태 조회 |
| `kubectl get pods -o wide` | 배치된 노드, 파드 IP 등 추가 정보 포함 조회 |
| `kubectl describe pod <파드명>` | 상세 상태(`Conditions`: Initialized, Ready 등) 및 `Events` 타임라인 확인 |
| `kubectl logs <파드명> [-c <컨테이너명>]` | 컨테이너 로그 확인 (단일 컨테이너일 경우 `-c` 생략 가능) |
| `kubectl delete -f pod.yaml` | 매니페스트에 정의된 파드 삭제 |

---

## 5. 실습 테스트(Practice Test) 가이드

### 5.1 환경 구성 및 문제 유형
* **접속 환경**: 키보드 입력이 필수이므로 PC 또는 노트북을 사용한다. (로딩은 보통 30초 이내, 간혹 수 분 소요)
* **화면 구성**: 좌측은 **퀴즈 포털**(문제, 진행률, 답안, 주제당 5~15문항), 우측은 **인터랙티브 터미널**(Linux 셸, Docker 호스트, Kubernetes 컨트롤 플레인).
* **UI 제어**: `Skip`(건너뛴 문제는 보통 되돌아갈 수 없음), `New Terminal`(추가 터미널 열기), 진행률 표시기.

| 문제 유형 | 수행 내용 | 예시 |
| :--- | :--- | :--- |
| **정보 조회** | 클러스터 환경을 조회해 정답 선택 | 파드 상태나 노드 라벨 확인 |
| **실습 변경** | 리소스를 직접 생성·수정하고 상태 검증 | 파드/서비스 배포 후 `kubectl get` 확인 |
| **명세 기반 구성** | 주어진 스펙과 정확히 일치하는 YAML 적용 | 요구사항대로 매니페스트 작성·적용 |
| **시나리오 객관식** | 트러블슈팅 또는 설계 관점의 개념 문제 | 장애 원인 분석 및 해결 방안 선택 |

### 5.2 시험 필수 도구(`vi`, `kubectl`) 및 학습 요령
실제 자격증 시험에서는 `vi` 등 제한된 에디터만 제공되므로 조작법을 익혀야 한다.
* **`vi` 기본 조작**: 열기(`vi filename.yaml`) → 입력 모드(`i`) → 저장 후 종료(`Esc` 후 `:wq`) / 저장 없이 종료(`Esc` 후 `:q!`)
* **기본 터미널 명령 예시**:
  ```bash
  kubectl get pods
  kubectl expose pod nginx --port=80 --type=NodePort
  ```
* **임시(Ephemeral) 세션 주의**: 세션은 약 1시간 유지되며 종료·유휴 타임아웃 시 작업 내용이 모두 삭제되므로 개인 자격 증명이나 영구 데이터를 저장하지 않는다. (일시적 끊김 시 창 새로고침으로 재연결 가능)
* **학습 전략**: 공식 문서와 `man` 페이지를 참고해 스스로 해결하는 습관을 들인다. 채점은 리소스 이름, `kind`, 라벨, YAML 들여쓰기의 정확한 일치를 검사하므로 세부 사항을 꼼꼼히 확인하고, 막힐 때는 제공되는 Hint와 Solution을 활용한다.
