# Lab 05 — Identity & Observability

> **목표**: 에이전트의 인증(인바운드/아웃바운드)을 구성하고, 관측성을 켜서
> 실행 경로를 추적·디버깅한다.
> **다루는 서비스**: AgentCore Identity, AgentCore Observability
> **예상 시간**: 90분

---

## Part A — Identity (인증·자격증명)

### 배경

**AgentCore Identity**는 에이전트·워크로드의 ID와 인증·자격증명을 관리합니다.
각 에이전트는 고유 ARN을 받아 정밀한 접근 제어 대상이 됩니다.

#### 인증의 두 방향

| 방향 | 설명 | 수단 |
| --- | --- | --- |
| **인바운드(inbound)** | 호출자가 에이전트에 인증하는 방식 | AWS IAM, JWT |
| **아웃바운드(outbound)** | 에이전트가 외부 서비스에 접근할 때 쓰는 자격증명 | OAuth 2.0 토큰, API 키 |

#### 주요 기능

- **통합 디렉터리**: 각 에이전트에 고유 ARN 부여
- **토큰 볼트(token vault)**: OAuth 2.0 토큰·클라이언트 자격증명·API 키를
  AWS KMS로 암호화 저장
- **OAuth 2.0 플로우**: 머신 대 머신(M2M), 사용자 위임(user-delegated) 모두 지원
- **IdP 호환**: Amazon Cognito, Okta, Microsoft Entra ID, Auth0 등

자격증명 설정은 안전하게 저장되며 에이전트 코드에서 **ARN으로 참조**합니다.

### Step 1 — 비-Bedrock 공급자용 자격증명 추가

```bash
cd MyAgent
agentcore add credential   # API 키 또는 OAuth 자격증명 공급자 등록
agentcore deploy
```

### Step 2 — 아웃바운드 OAuth 자격증명 공급자 등록 (예: GitHub/Slack)

SDK 예시 — OAuth2 자격증명 공급자 생성:

```python
import boto3

client = boto3.client("bedrock-agentcore-control")

client.create_oauth2_credential_provider(
    name="github-provider",
    credentialProviderVendor="GithubOauth2",
    oauth2ProviderConfigInput={
        "githubOauth2ProviderConfig": {
            "clientId": "<client-id>",
            "clientSecret": "<client-secret>",
        }
    },
)
```

에이전트 코드에서는 ARN으로 참조하여 토큰을 가져옵니다(볼트가 저장·갱신 관리).

### Step 3 — 인바운드 인증 구성

에이전트 엔드포인트 호출자가 IAM 또는 JWT로 인증하도록 설정합니다.
JWT의 경우 신뢰할 IdP(예: Cognito 사용자 풀)의 디스커버리 URL과 허용 audience를
지정합니다.

### 검증

- [ ] API 키/OAuth 자격증명 공급자 등록
- [ ] 에이전트가 ARN으로 외부 서비스 토큰을 가져와 호출 성공
- [ ] 인바운드 인증(IAM 또는 JWT)이 적용됨을 확인

---

## Part B — Observability (관측성)

### 배경

**AgentCore Observability**는 OpenTelemetry(OTEL) 호환 형식으로 트레이스·로그·
메트릭을 방출하고 **Amazon CloudWatch**와 통합됩니다. 에이전트 실행의 각 단계를
시각화하여 실행 경로 검사, 중간 출력 감사, 병목·실패 디버깅이 가능합니다.

Runtime, Memory, Gateway, 빌트인 도구, Identity 리소스에 대한 빌트인 메트릭을 제공합니다.

### Step 1 — CloudWatch Transaction Search 활성화 (1회성)

전체 관측성 데이터(메트릭·스팬·트레이스)를 보려면 **CloudWatch Transaction
Search**를 한 번 활성화해야 합니다.

1. CloudWatch 콘솔 → **Application Signals** → **Transaction Search**
2. Transaction Search 활성화 (X-Ray 트레이스 수집 설정)

### Step 2 — 커스텀 계측 (선택)

커스텀 런타임 메트릭까지 보려면 **AWS Distro for OpenTelemetry(ADOT) SDK**로
코드를 계측합니다.

```python
# ADOT 자동 계측으로 실행
# pip install aws-opentelemetry-distro
# opentelemetry-instrument python app/MyAgent/main.py
```

### Step 3 — CLI로 트레이스·로그 확인

```bash
agentcore logs --since 30m
agentcore logs --level error
agentcore traces list
agentcore traces get <trace-id>
```

### Step 4 — CloudWatch 대시보드에서 확인

- **GenAI Observability** 대시보드에서 에이전트 실행 경로 시각화
- **Identities** 대시보드: 아웃바운드 인증 요청, OAuth 토큰/ API 키 fetch 수,
  에러율 등 인증 메트릭 확인
- 트레이스를 드릴다운하여 지연·실패 원인 분석

### 관측 가능한 주요 메트릭 (Identity 예)

- 사용량(usage): API 호출 수, 스로틀 수
- 권한 부여(authorization): 워크로드 액세스 토큰 fetch 성공/실패/스로틀
- 리소스 접근(resource access): OAuth2 토큰·API 키 fetch 작업

### 검증

- [ ] CloudWatch Transaction Search 활성화
- [ ] `agentcore traces`로 실행 경로 확인
- [ ] CloudWatch에서 에이전트/인증 메트릭 확인
- [ ] 의도적으로 에러를 유발해 디버깅 흐름 체험

## 참고

- [Add observability to AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-configure.html)
- [Features of AgentCore Identity](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/key-features-and-benefits.html)
- [AgentCore Identity](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/identity.html)

## 다음 단계

→ [02-학습계획.md](../docs/02-학습계획.md)의 **7단계 통합 미니 프로젝트**로 배운 것을 결합하세요.
