# Bank of Anthos | AWS EKS 배포와 서비스별 CI

## 프로젝트 개요

[Google의 오픈소스 Bank of Anthos](https://github.com/GoogleCloudPlatform/bank-of-anthos)를 AWS EKS에 배포한 PoC입니다. 원본의 은행 업무 기능을 사용하고, **변경된 서비스만 검사해 AWS와 GCP에 같은 이미지를 배포할 수 있는지** 확인했습니다. 실제 개인정보나 금융정보를 입력하지 마세요.

[6개 서비스 CI 실행](https://github.com/qkrwlgh335-lab/bank-of-anthos-app/actions/runs/33596476481) · [검증 기록](docs/phase1-cicd.md) · [배포 인프라와 Argo CD](https://github.com/qkrwlgh335-lab/bank-of-anthos-gitops)

## 기술 스택

- **빌드와 검사** · GitHub Actions, Docker, Python, Java 17, Maven, Trivy
- **이미지 배포** · Amazon ECR, Google Artifact Registry, AWS OIDC, GCP Workload Identity Federation
- **실행 환경** · Amazon EKS, ALB, RDS PostgreSQL, Redis, Kustomize, Argo CD

## 아키텍처

```mermaid
flowchart LR
  Diff[변경 경로] --> CI[서비스별 테스트 및 빌드]
  CI --> Scan[Trivy 검사]
  Scan -->|배포 실행| ECR[Amazon ECR]
  ECR --> GAR[Artifact Registry]
  GAR --> Check[digest 비교]
  Check -->|일치 및 필수 검사 통과| PR[GitOps 태그 변경 PR]
  PR -->|병합| Argo[Argo CD]
  Argo --> EKS[Amazon EKS]
```

사용자 요청은 ALB에서 `frontend`로 들어갑니다. 계정·연락처는 `userservice`와 `contacts`가, 원장 쓰기·잔액·거래 내역은 `ledgerwriter`, `balancereader`, `transactionhistory`가 맡습니다. 클러스터에 적용할 배포 상태는 [GitOps 저장소](https://github.com/qkrwlgh335-lab/bank-of-anthos-gitops/tree/main/gitops)에서 관리합니다.

## 개인 담당 범위

Google 샘플의 AWS 배포 설정과 CI를 구성하고 서비스별 실행 결과와 배포 후 응답을 확인했습니다. 코드 작성과 수정에는 Codex를 활용했습니다.

- [변경 감지](.github/scripts/changed_services.py)로 서비스별 경로를 나누고 공통 빌드 파일 변경 시 6개를 모두 선택했습니다.
- [CI 워크플로](.github/workflows/ci.yml)에서 수정 가능한 HIGH·CRITICAL 취약점이 있으면 배포를 막았습니다. PR 검사에서는 레지스트리에 이미지를 올리지 않습니다.
- 동일 커밋으로 재시도할 때 기존 ECR 이미지를 재사용하고, 두 레지스트리의 digest가 일치해야 [배포 태그](.github/scripts/update_gitops.py)를 변경하도록 구성했습니다.

## 주요 문제와 해결 과정

**빌드에 성공한 Python 이미지가 실행되지 않았습니다.** CI 작업 디렉터리의 가상환경이 Docker 빌드 중 컨테이너용 환경을 덮어써서 Gunicorn 실행 파일을 찾지 못했습니다. [Python 서비스 3곳의 빌드 컨텍스트에서 .venv를 제외](https://github.com/qkrwlgh335-lab/bank-of-anthos-app/commit/0c42a52d25a7e2f572f8f6078055fa79fa2e5c98)하고 해당 서비스만 다시 배포했습니다.

## 검증 결과와 증거

| 검증 항목 | 확인한 결과 |
| --- | --- |
| [선택 빌드](https://github.com/qkrwlgh335-lab/bank-of-anthos-app/actions/runs/33551155972) | Python 서비스 3개만 실행하고 [해당 태그만 갱신](https://github.com/qkrwlgh335-lab/bank-of-anthos-gitops/commit/f607cf22d28b437e0c8770d00bf3ac23e6431fde) |
| [전체 회귀 검사](https://github.com/qkrwlgh335-lab/bank-of-anthos-app/actions/runs/33596476481) | 6개 서비스 검사와 이미지 게시, 필수 검사, GitOps 태그 갱신 성공 |
| [EKS 배포 기록](https://github.com/qkrwlgh335-lab/bank-of-anthos-gitops/blob/main/docs/cicd-validation.md) | 앱 6개와 Redis 각각 1/1 Ready, ALB `/ready`와 데모 로그인 후 `/home`에서 HTTP 200 |

위 실행은 2026년 9월 당시 기록입니다. 이후 [이미지 재사용](https://github.com/qkrwlgh335-lab/bank-of-anthos-app/commit/99608b4c11a91e1828705ddc3b085f51e8d724ee)과 [보호 브랜치 PR 방식](https://github.com/qkrwlgh335-lab/bank-of-anthos-app/commit/9e9d24cacff17c1ae04981cd57d60c421b297bd4)을 추가했습니다. 기존 실행 결과로 이 변경까지 검증했다고 보지 않습니다.

## 저장소 구조

| 경로 | 용도 |
| --- | --- |
| [src/](src/) · [LICENSE](LICENSE) | 샘플 서비스와 라이선스 |
| [.github/](.github/) | 서비스 선택, 빌드와 검사, 태그 갱신 |
| [kubernetes-manifests/](kubernetes-manifests/) · [infra/aws/dev/](infra/aws/dev/) | 초기 수동 배포 자료와 참고용 Terraform |
| [docs/phase1-cicd.md](docs/phase1-cicd.md) | 실행별 태그와 검증 결과 |

## 한계와 개선 방향

데모 로그인까지 확인했습니다. 실제 금융 거래의 정합성이나 부하 성능은 검증 범위에서 제외했습니다. 다음 단계는 두 레지스트리 중 한 곳에만 이미지가 남은 상황에서 재시도 경로를 시험하고, 배포 후 요청 검사를 자동화하는 것입니다.

<details>
<summary>초기 AWS 수동 배포 절차와 서비스 설명 보기</summary>

아래는 별도 실습 절차입니다. 현재 GitOps 환경과 혼용하지 마세요. 예제 주소와 자격 증명은 사용 환경에 맞게 교체해야 하며 리소스 생성 시 요금이 발생합니다.

### 민감정보 처리

AWS 배포 시 비밀번호와 실제 접속 정보는 예제 파일에 기록하지 않는다.

- 환경 설정 예시는 `infra/aws/dev/terraform.tfvars.example`에 있다.
- 팀원은 이 파일을 `terraform.tfvars`로 복사해 환경별 값을 설정한다.
- 실제 `terraform.tfvars`는 Git에서 제외된다.
- DB와 Redis 비밀번호는 Git에서 제외된 `terraform.tfvars`의 sensitive 변수로 입력한다.
- DB와 Redis endpoint는 생성된 AWS 리소스에서 참조한다.
- 런타임 연결정보는 Secrets Manager와 Kubernetes Secret으로 전달한다.

```powershell
cd infra/aws/dev
Copy-Item terraform.tfvars.example terraform.tfvars
```

`terraform.tfvars.example`의 `CHANGE_ME` 값을 실제 DB 비밀번호와 Redis token으로 교체한다. 실제 `terraform.tfvars`에는 비밀번호가 들어가므로 절대 커밋하거나 공유하지 않는다. Access Key와 생성된 DB/Redis endpoint는 넣지 않는다.

다음 파일은 Git이나 공유 ZIP에 포함하면 안 된다.

```text
terraform.tfvars
infra/aws/dev/terraform.tfstate*
infra/aws/dev/*.tfplan
infra/aws/dev/.terraform/
*.key
*.pem
kubeconfig-*
AWS credentials 파일
```

원본 GCP 예제인 `iac/` 아래에는 별도의 tfvars와 데모 설정이 남아 있지만 현재 AWS 배포에서는 사용하지 않는다. 원본 로컬 Kubernetes DB 매니페스트의 예제 계정도 AWS 배포 경로에서는 사용하지 않는다.

### 1. 앱 목적과 사용자 기능

마이크로서비스 기반 은행 업무 흐름을 AWS EKS에서 실행하고 검증하기 위한 앱이다.

- 회원가입
- 로그인 및 로그아웃
- 계좌번호와 현재 잔액 조회
- 거래 내역 조회
- 계좌 입금(Deposit Funds)
- 다른 계좌로 송금(Send Payment)
- 송금 대상 연락처 조회 및 추가

로그인 후에는 여러 메뉴 페이지 대신 하나의 계좌 대시보드에서 잔액, 입금, 송금, 거래 내역을 제공한다.

회원가입 시 Redis에서 사용자 이름 단위 분산 잠금을 획득한다. Redis는 동시 가입 요청 제어에만 사용하며 사용자 정보의 원본 저장소는 PostgreSQL이다.

### 2. 파일 구조와 역할

AWS 작업 시 아래 경로만 우선 확인하면 된다.

```text
bank-of-anthos-main/
├─ README.md                    이 문서
├─ kustomization.yaml          AWS EKS 배포 진입점
├─ src/                        실제 애플리케이션 코드
│  ├─ frontend/                웹 화면
│  ├─ accounts/
│  │  ├─ userservice/          가입·로그인·JWT·Redis 잠금
│  │  ├─ contacts/             송금 연락처
│  │  └─ accounts-db/          Accounts DB schema
│  └─ ledger/
│     ├─ ledgerwriter/         거래 기록
│     ├─ balancereader/        잔액 조회
│     ├─ transactionhistory/   거래 내역 조회
│     └─ ledger-db/            Ledger DB schema
├─ deploy/aws-eks/             AWS Ingress, 설정, DB 초기화 파일
├─ infra/aws/dev/              참고용 AWS Terraform
└─ kubernetes-manifests/       Deployment와 Service 원본
```

현재 AWS 배포에서 사용하지 않는 원본 참고 폴더:

```text
iac/       GCP/Anthos Terraform 및 CI/CD 예제
extras/    GKE, ASM, Cloud SQL 등의 추가 예제
docs/      원본 프로젝트 문서
```

Kustomize는 저장소 루트에서 실행한다.

```powershell
kubectl apply -k .
```

`deploy/aws-eks`에서 실행하면 상위 경로의 매니페스트를 읽지 못하는 Kustomize 보안 오류가 발생할 수 있다.

### 3. 6개 마이크로서비스 역할

| 서비스 | 기술 | 역할 |
| --- | --- | --- |
| `frontend` | Python/Flask | 로그인, 가입, 계좌 대시보드, 백엔드 호출 |
| `userservice` | Python/Flask | 회원가입, 로그인, JWT, Redis 가입 잠금 |
| `contacts` | Python/Flask | 송금 대상 연락처 조회 및 저장 |
| `ledgerwriter` | Java/Spring Boot | 입금과 송금 거래 검증 및 기록 |
| `balancereader` | Java/Spring Boot | 계좌 잔액 조회 |
| `transactionhistory` | Java/Spring Boot | 거래 내역 조회 |

데이터 저장소:

- Accounts DB: RDS PostgreSQL
- Ledger DB: RDS PostgreSQL
- 회원가입 잠금: EKS 내부 Redis Deployment

서비스 검색은 Eureka 대신 Kubernetes Service와 DNS를 사용한다. frontend는 `userservice:8080`, `ledgerwriter:8080`과 같은 이름으로 백엔드를 호출한다.

```text
Internet
  -> AWS ALB
  -> frontend ClusterIP Service
  -> frontend Pod
  -> 5개 backend Service
  -> RDS PostgreSQL / EKS 내부 Redis
```

### 4. Terraform 인프라 생성

필요 도구:

- AWS CLI v2
- Terraform
- Docker Desktop
- kubectl
- OpenSSL

```powershell
aws sts get-caller-identity --profile <AWS_PROFILE>

cd infra/aws/dev
Copy-Item terraform.tfvars.example terraform.tfvars
terraform init
terraform plan -out=tfplan
terraform apply tfplan
terraform output
```

이 저장소의 Terraform은 원본 참고 구현이다. 현재 PoC의 실제 VPC, EKS, managed node group, ECR, Secrets Manager와 add-on은 별도 GitOps 저장소의 Terraform이 관리한다.

팀 환경에서는 S3 remote state, state locking, VPC 주소, RDS Multi-AZ/backup, Redis failover, NAT Gateway 비용과 EKS node 크기를 별도로 결정한다.

```powershell
aws eks update-kubeconfig `
  --name <CLUSTER_NAME> `
  --region <AWS_REGION> `
  --profile <AWS_PROFILE>

kubectl get nodes
```

### 5. ECR 이미지 빌드 및 Push

저장소 루트에서 실행한다.

```powershell
.\deploy\aws-eks\build-and-push.ps1 `
  -AccountId <AWS_ACCOUNT_ID> `
  -Region <AWS_REGION> `
  -Tag <NEW_TAG> `
  -Profile <AWS_PROFILE>
```

스크립트는 6개 서비스 이미지를 각각 빌드해 `bank-app/<SERVICE>` ECR repository로 Push한다.

ECR tag는 immutable이므로 기존 태그를 덮어쓰지 않는다. 새 버전, Git commit SHA 또는 릴리스 버전을 사용한다.

Push 후 루트 `kustomization.yaml`의 ECR account ID, region 및 각 서비스 `newTag`를 팀 환경에 맞게 변경한다. 운영 배포는 가능하면 image digest로 고정한다.

### 6. ALB Controller

외부 요청은 AWS Load Balancer Controller가 생성한 ALB를 통해 frontend로 전달된다.

필수 구성:

- AWS Load Balancer Controller
- `kube-system/aws-load-balancer-controller` ServiceAccount
- Controller 전용 IAM role과 IAM policy
- EKS Pod Identity association
- cluster name, AWS region 및 VPC ID Controller 인자
- `alb` IngressClass

노드 IAM role에 Controller 권한을 직접 추가하는 대신 EKS Pod Identity를 권장한다.

```powershell
kubectl rollout status deployment/aws-load-balancer-controller `
  -n kube-system --timeout=180s

kubectl get pods -n kube-system `
  -l app.kubernetes.io/name=aws-load-balancer-controller

kubectl get ingressclass alb
```

`deploy/aws-eks/ingress.yaml`은 인터넷 공개 ALB와 IP Target을 사용한다.

```yaml
alb.ingress.kubernetes.io/scheme: internet-facing
alb.ingress.kubernetes.io/target-type: ip
```

### 7. PostgreSQL·Redis·Secret 구성

애플리케이션은 다음 Kubernetes Secret을 참조한다.

`bank-app-secrets`:

```text
ACCOUNTS_DB_URI
SPRING_DATASOURCE_URL
SPRING_DATASOURCE_USERNAME
SPRING_DATASOURCE_PASSWORD
REDIS_URL
```

`jwt-key`:

```text
jwtRS256.key
jwtRS256.key.pub
```

DB와 Redis 비밀번호는 현재 Git에서 제외된 `terraform.tfvars`로 Terraform에 전달되고, Terraform이 AWS Secrets Manager runtime secret에 저장한다. 애플리케이션에는 External Secrets Operator를 통해 Kubernetes Secret으로 동기화하는 방식을 권장한다. YAML, `.env` 또는 Git에는 실제 값을 저장하지 않는다.

JWT 키 생성 예시:

```powershell
openssl genrsa -out jwtRS256.key 4096
openssl rsa -in jwtRS256.key -pubout -out jwtRS256.key.pub

kubectl create secret generic jwt-key -n bank-app `
  --from-file=jwtRS256.key `
  --from-file=jwtRS256.key.pub
```

private key는 Git에 추가하지 말고 안전한 비밀 저장소로 이동하거나 사용 후 삭제한다.

DB schema:

```text
src/accounts/accounts-db/initdb/0-accounts-schema.sql
src/ledger/ledger-db/initdb/0_init_tables.sql
```

개발 환경에서는 `deploy/aws-eks/db-init-job.yaml`을 참고한다. 운영 환경에서는 별도 DB migration 절차를 권장한다.

테스트 DB는 인메모리 SQLite이고 운영 DB는 PostgreSQL이다.

### 8. Kubernetes 배포와 검증

배포 전 ECR 이미지 tag, `bank-app-secrets`, `jwt-key`, DB schema 및 ALB Controller 상태를 확인한다.

저장소 루트에서 실행한다.

```powershell
kubectl apply -k .
```

```powershell
kubectl get deployments,pods,services -n bank-app
kubectl get ingress -n bank-app
kubectl get targetgroupbindings -n bank-app
```

정상 기준:

- 6개 Deployment `READY 1/1`
- 애플리케이션 Pod 모두 `Running`
- 애플리케이션 Service 모두 `ClusterIP`
- Ingress에 ALB 주소 표시
- TargetGroupBinding `TARGET-TYPE`이 `ip`
- AWS Target Group의 frontend Pod IP가 `healthy`

```powershell
$AlbHost = kubectl get ingress bank-app -n bank-app `
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'

curl.exe "http://$AlbHost/ready"
curl.exe -I "http://$AlbHost/"
```

기대 결과:

- `/ready`: HTTP 200 및 `ok`
- `/`: 로그인 화면 또는 계좌 화면
- 회원가입 및 로그인 성공
- 동일 사용자 이름 재가입 차단
- 입금과 송금 후 잔액 및 거래 내역 반영

userservice 로컬 테스트:

```powershell
cd src/accounts/userservice
uv sync
uv run pytest
```

운영 공개 전에는 ACM 인증서와 HTTPS, NetworkPolicy, 로그·메트릭·알람 및 데이터 백업 정책을 추가해야 한다. EKS, NAT Gateway, RDS 및 ALB는 실행 중 비용이 발생한다.

</details>
