# CloudShield Lab | AWS 기반 서비스 보안 구축

동일한 파일 공유 서비스 **SentinelShare**를 서로 다른 보안 설정으로 배포해, AWS 방어 계층이 요청 경로와 데이터 접근, 보안 로그에 어떤 차이를 만드는지 비교한 팀 프로젝트입니다.

## 프로젝트 개요

사용자는 웹에서 로그인하고 파일을 업로드·조회·삭제하거나 만료 시간이 있는 공유 링크를 발급합니다. 프로젝트는 이 업무 흐름에 CloudFront, AWS WAF, 보안 그룹, 비공개 S3를 적용하고, 정상 요청의 성공 여부와 통제 대상 요청의 차단 여부를 함께 관찰했습니다. 팀 프로젝트에서 사용한 배포 자동화와 관제까지 아래에 정리했습니다. [팀 원본 저장소](https://github.com/CloudShield-Lab/CloudShield_Lab)

## 시스템 구성

```mermaid
flowchart LR
  U["사용자"] --> E["CloudFront / AWS WAF"]
  E -->|"정적 웹"| S["S3 프런트엔드 오리진"]
  E -->|"API"| A["EC2 / SentinelShare API"]
  A --> P["PostgreSQL"]
  A --> F["비공개 S3 파일 버킷"]
  A -. "호스트·앱 로그" .-> W["Wazuh / OpenSearch"]
  E -. "방어 지표" .-> L["CloudWatch"]
  D["비교 대시보드 / ECS Fargate"] --> R["환경별 결과·로그 비교"]
```

## 인프라와 보안 통제

| 계층 | 팀 프로젝트의 구성 |
| --- | --- |
| 네트워크 | VPC의 공개·비공개 서브넷, 라우팅 테이블, 보안 그룹으로 외부 진입점과 내부 서비스를 분리했습니다. 구축 가이드는 중앙 관제망과 서비스망 사이의 VPC 피어링도 설명합니다. |
| 요청 경로 | CloudFront에서 뷰어 HTTPS를 적용하고 WAF 관리형 규칙과 요청 빈도 제한을 연결했습니다. 팀 구성은 EC2 오리진으로의 직접 인입도 보안 그룹으로 제한했습니다. |
| 저장소 | 프런트엔드 정적 파일은 CloudFront OAC와 S3 버킷 정책으로 접근을 제어했습니다. 사용자 파일은 별도의 비공개 S3에 저장하고, 애플리케이션에서 인증과 만료를 확인합니다. |
| 배포·권한 | GitHub Actions가 AWS OIDC로 역할을 위임받습니다. 프런트엔드는 S3에 배포하고, ECR 이미지를 사용해 백엔드는 EC2에, 비교 대시보드는 ECS Fargate에 배포했습니다. Terraform과 수동 구축 절차를 함께 다뤘습니다. |
| 관제 | CloudWatch로 앱 로그와 지표를 확인하고 Wazuh의 호스트 보안 이벤트를 OpenSearch에서 조회했습니다. 대시보드는 응답과 로그를 환경별로 비교합니다. |

## 이 저장소에서 확인할 수 있는 것

- [AWS WAF Terraform 모듈](infra/terraform/modules/waf) · Web ACL, 관리형 규칙 및 요청 제한
- [CloudFront Terraform 모듈](infra/terraform/modules/cloudfront) · 배포, 캐시 동작, OAC 및 S3 버킷 정책
- [방어 설정 검증 기준](docs/verification.md) · HTTPS 전환, S3 직접 접근 제한, WAF 연결 및 정상 서비스 동작

여기서 제공하는 코드의 범위는 WAF와 CloudFront 모듈입니다. 모듈을 배포하려면 Terraform 루트 구성과 검증용 AWS 환경, S3 및 애플리케이션 오리진을 준비합니다. CloudFront 범위의 WAF 리소스에는 `us-east-1` 공급자를 사용합니다.
