# Terraform IaC 도입 배경 및 효과

## 1. ☁️ AWS 인프라 통합 전환 배경

기존 solid-connection 서비스는 **OCI(Oracle Cloud Infrastructure)와 AWS**를 혼합하여 운영하고 있었습니다. 두 클라우드 플랫폼에 인프라가 분산되어 있어 관리 복잡도가 높았으며, 각 플랫폼별로 콘솔 접근 권한·네트워크 구성·모니터링 체계를 별도로 유지해야 하는 운영 부담이 존재했습니다.

이후 팀의 인프라 예산이 **AWS로 일원화**됨에 따라, OCI에서 운영 중이던 워크로드를 AWS로 이전하고 모든 인프라를 AWS 단일 플랫폼에서 통합 관리하는 방향으로 전환하였습니다.

---

## 2. 🤔 Terraform 도입 배경

AWS 통합 이전 시점까지는 인프라를 **AWS 콘솔에서 수동으로 구성**하고 있었습니다. 수동 관리 방식은 팀 규모가 작을 때는 큰 문제가 없었으나, 환경 수가 늘어나고 팀원이 증가하면서 다음과 같은 한계가 드러났습니다.

### 수동 관리 방식의 한계

- **재현 불가능한 인프라**: 콘솔에서 직접 설정한 내용은 별도로 기록하지 않으면 동일한 환경을 다시 만들기 어렵습니다.
- **환경 간 설정 불일치**: prod, stage 등 여러 환경의 설정이 시간이 지날수록 달라지는 구성 드리프트(Configuration Drift)가 발생합니다.
- **변경 이력 부재**: 누가 언제 무엇을 변경했는지 추적이 어려워 장애 원인 파악이 느립니다.
- **협업 시 충돌 위험**: 여러 팀원이 동시에 콘솔을 수정할 경우 의도치 않은 변경이 발생할 수 있습니다.
- **온보딩 비용**: 신규 팀원이 인프라 구조를 파악하려면 직접 콘솔을 탐색해야 합니다.

이러한 문제를 해결하기 위해 **Terraform을 이용한 IaC(Infrastructure as Code) 방식**을 도입하였습니다.

---

## 3. 🔧 Terraform 적용 과정

### 3.1 상태(State) 관리 체계 구축

인프라 상태를 팀 전체가 공유할 수 있도록 **S3 Remote Backend**를 구성하였습니다. Terraform 1.10+의 S3 네이티브 락 기능을 활용하여 DynamoDB 없이도 동시 수정을 방지하는 락 메커니즘을 확보하였습니다.

환경별로 state 파일을 분리하여 각 환경의 변경이 독립적으로 관리됩니다.

| 환경 | State 경로 |
|------|-----------|
| global (공유 자원) | `env/global/terraform.tfstate` |
| prod | `env/prod/terraform.tfstate` |
| stage | `env/stage/terraform.tfstate` |
| load_test | `env/load_test/terraform.tfstate` |
| monitoring | `env/monitoring/terraform.tfstate` |

### 3.2 모듈 구조 설계

환경 간 중복 코드를 줄이고 일관성을 확보하기 위해 공통 인프라를 모듈로 분리하였습니다.

| 모듈 | 관리 대상 |
|------|---------|
| `app_stack` | EC2, RDS, Security Group (prod/stage 공통) |
| `monitoring_stack` | 모니터링용 EC2, Security Group |
| `shared_resources` | S3, CloudFront, Lambda, ACM (전 환경 공유) |
| `common` | EC2 초기화 스크립트 등 공용 파일 |

### 3.3 환경 분리

`environment/` 디렉토리 아래 각 환경을 독립적인 배포 단위로 구성하였습니다. 각 환경은 자체 state 파일과 tfvars를 가지며, 환경 간 리소스가 격리됩니다.

### 3.4 민감 변수 관리

tfvars 형태의 민감 변수는 **git submodule**(`config/secrets/`)로 분리하여 메인 레포지토리에 노출되지 않도록 관리합니다.

### 3.5 IAM 및 인증 체계

- **Bootstrap**: tfstate S3 버킷, OIDC Provider, GitHub Actions IAM Role을 별도 bootstrap 디렉토리에서 관리합니다.
- **OIDC 인증**: 장기 자격증명(Access Key) 대신 GitHub Actions OIDC를 통해 단기 토큰으로 AWS에 인증합니다.
- **Role 분리**: PR 환경(plan 전용)과 main 브랜치(apply 전용) 롤을 분리하여 최소 권한 원칙을 적용합니다.
- **로컬 개발자**: 읽기 전용 IAM 정책 부여 → 로컬에서 `terraform plan`만 가능하며, apply는 CI/CD에서만 실행됩니다.

---

## 4. ✅ Terraform 적용 효과

### 인프라 재현성 확보

모든 인프라 구성이 코드로 정의되어, 동일한 환경을 언제든지 동일하게 재현할 수 있습니다. 실수로 리소스를 삭제하거나 설정을 변경해도 코드를 기반으로 복구가 가능합니다.

### 변경 이력 추적

인프라 변경이 git 커밋으로 기록되어 누가 언제 무엇을 왜 변경했는지 코드 리뷰와 git log를 통해 추적할 수 있습니다.

### 환경 간 일관성 유지

모듈 기반 구조로 prod와 stage가 동일한 모듈을 사용하므로, 환경 간 구성 드리프트가 발생하지 않습니다.

### 보안 강화

- 장기 자격증명 없이 OIDC 기반 단기 토큰으로 AWS에 접근합니다.
- apply 권한은 GitHub Actions에서만 행사 가능하며, 로컬 apply는 불가합니다.
- Plan Role과 Apply Role을 분리하여 PR 단계에서의 권한을 최소화합니다.

### 인프라 변경의 가시성

`terraform plan` 결과가 PR 코멘트로 자동 게시되어, 팀 전체가 인프라 변경 사항을 코드 리뷰 시점에 확인할 수 있습니다. 예상치 못한 리소스 변경이나 삭제를 사전에 감지할 수 있습니다.

### 온보딩 비용 절감

신규 팀원이 코드 구조만 파악하면 전체 인프라를 이해할 수 있습니다. 콘솔을 직접 탐색하지 않아도 모듈과 환경 디렉토리 구조에서 인프라 전체 그림을 파악할 수 있습니다.
