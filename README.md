# AWS Bedrock AgentCore 학습 프로젝트

Amazon Bedrock AgentCore를 학습하고 직접 실습하기 위한 프로젝트입니다.
서비스의 기능을 단계별로 이해하고, 실제로 에이전트를 만들어 배포·운영하는 과정을 다룹니다.

> **AgentCore란?** 프레임워크와 파운데이션 모델에 종속되지 않고, AI 에이전트를
> 프로덕션 수준으로 배포·운영할 수 있게 해주는 AWS의 모듈형 에이전트 플랫폼입니다.
> (2025년 10월 GA)

## 이 프로젝트로 얻는 것

- AgentCore를 구성하는 모듈형 서비스(Runtime, Memory, Gateway, Identity 등)의 역할과 관계 이해
- AgentCore CLI를 사용해 에이전트를 스캐폴딩 → 로컬 테스트 → 배포 → 호출하는 전체 흐름 체험
- 메모리, 도구 연동(Gateway), 코드 실행 등 핵심 기능을 직접 붙여 보며 학습
- 관측성(Observability)으로 에이전트 동작을 추적·디버깅하는 방법 습득

## 문서 구성

| 문서 | 내용 |
| --- | --- |
| [docs/01-개요.md](docs/01-개요.md) | AgentCore가 무엇이고 어떤 서비스로 구성되는지, 언제 쓰는지 |
| [docs/02-학습계획.md](docs/02-학습계획.md) | 단계별 학습 로드맵과 체크리스트 |
| [docs/03-사전준비.md](docs/03-사전준비.md) | 계정·CLI·모델 액세스 등 실습 환경 준비 |

## 실습 랩

| 랩 | 주제 | 다루는 서비스 |
| --- | --- | --- |
| [labs/lab01-첫-에이전트.md](labs/lab01-첫-에이전트.md) | CLI로 첫 에이전트 배포·호출 | Runtime |
| [labs/lab02-메모리.md](labs/lab02-메모리.md) | 단기/장기 메모리 붙이기 | Memory |
| [labs/lab03-gateway-도구.md](labs/lab03-gateway-도구.md) | Lambda/API를 MCP 도구로 변환 | Gateway |
| [labs/lab04-빌트인-도구.md](labs/lab04-빌트인-도구.md) | 코드 실행·브라우저 도구 사용 | Code Interpreter, Browser |
| [labs/lab05-identity-observability.md](labs/lab05-identity-observability.md) | 인증·자격증명, 추적·디버깅 | Identity, Observability |

## 빠른 시작

```bash
# 1. AgentCore CLI 설치 (Node.js 20+ 필요)
npm install -g @aws/agentcore

# 2. 프로젝트 스캐폴딩
agentcore create --name MyAgent --framework Strands --model-provider Bedrock

# 3. 로컬 테스트
cd MyAgent && agentcore dev

# 4. 배포 후 호출
agentcore deploy
agentcore invoke --prompt "Hello, what can you do?"
```

자세한 내용은 [docs/03-사전준비.md](docs/03-사전준비.md)부터 시작하세요.

## 참고 자료

- [공식 개발자 가이드](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [AgentCore 코드 샘플](https://github.com/awslabs/amazon-bedrock-agentcore-samples)
- [AgentCore CLI (GitHub)](https://github.com/aws/agentcore-cli)
- [AgentCore Python SDK](https://github.com/aws/bedrock-agentcore-sdk-python)
