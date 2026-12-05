<h1 align="center">🛡️ SentinelShare | AWS 기반 서비스 보안 구축</h1>

<p align="center"><strong>파일 공유 서비스의 AWS 방어 계층 설계와 검증</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Cloud-FF9900?logo=aws" alt="AWS" />
  <img src="https://img.shields.io/badge/Terraform-IaC-844FBA?logo=terraform" alt="Terraform" />
  <img src="https://img.shields.io/badge/CloudFront-CDN-FF9900?logo=cloudfront" alt="CloudFront" />
  <img src="https://img.shields.io/badge/WAF-Web%20ACL-FF9900?logo=waf" alt="WAF" />
</p>

> 팀 프로젝트의 방어 인프라 정리본입니다. [팀 원본 저장소](https://github.com/CloudShield-Lab/CloudShield_Lab) · [기준 커밋](https://github.com/CloudShield-Lab/CloudShield_Lab/commit/326c1ae9610b25d3c8a775c3ab17481d089f1036)

## 📋 프로젝트 개요

동일한 파일 공유 서비스에 네트워크와 스토리지의 보호 설정을 적용하고, CloudFront와 AWS WAF를 통해 요청과 정적 파일 접근을 제어하는 팀 프로젝트입니다.

## ✨ 주요 기능

| 방어 계층 | 구성 |
| --- | --- |
| 요청 필터링 | AWS WAF 관리형 규칙, 경로·쿼리 검사, 요청 빈도 제한 |
| 정적 파일 보호 | CloudFront Origin Access Control을 사용하는 S3 오리진과 버킷 정책 |
| 전송 보안 | CloudFront HTTPS 리디렉션과 보안 응답 헤더 |

## 🏗️ 시스템 아키텍처

```text
사용자 → CloudFront + AWS WAF
               ├─ 정적 콘텐츠 → S3 (OAC)
               └─ API 요청 → EC2 애플리케이션 오리진
```

## 📁 프로젝트 구조

- [`infra/terraform/modules/waf`](infra/terraform/modules/waf) · Web ACL 및 방어 규칙
- [`infra/terraform/modules/cloudfront`](infra/terraform/modules/cloudfront) · 배포, 캐시 동작, OAC 및 버킷 정책
- [`docs/verification.md`](docs/verification.md) · 방어 설정 검토 절차

## 🚀 Quick Start

1. WAF와 CloudFront 모듈의 `variables.tf`와 `outputs.tf`에서 입력·출력 계약을 확인합니다.
2. 별도 AWS 검증 환경에서 모듈을 호출하고, WAF Web ACL ARN을 CloudFront 입력으로 전달합니다. CloudFront용 WAF 리소스는 `us-east-1` 공급자를 사용합니다.
3. [검증 절차](docs/verification.md)에 따라 계획을 먼저 검토합니다.

이 저장소는 두 방어 모듈을 담고 있습니다. 배포에는 별도의 Terraform 루트 구성, AWS 환경, S3 및 애플리케이션 오리진이 필요합니다.
