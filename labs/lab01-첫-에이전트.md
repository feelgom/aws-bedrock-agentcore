# Lab 01 — 첫 에이전트 배포·호출 (Runtime)

> **목표**: AgentCore CLI로 에이전트를 스캐폴딩하고, 로컬에서 테스트한 뒤,
> 클라우드에 배포하여 호출까지 완료한다.
> **다루는 서비스**: AgentCore Runtime
> **예상 시간**: 30~60분

## 배경

**AgentCore Runtime**은 에이전트를 위한 서버리스 실행 환경입니다. 각 사용자 세션이
격리된 환경에서 실행되어 데이터 누출을 방지하며, 빠른 콜드스타트와 장시간 실행
워크로드를 지원합니다. CLI는 내부적으로 AWS CDK로 인프라를 프로비저닝합니다.

## 사전 조건

- [03-사전준비.md](../docs/03-사전준비.md) 완료
- `agentcore --version` 정상 출력

## Step 1 — 프로젝트 스캐폴딩

대화형 마법사로 생성:

```bash
agentcore create
```

마법사가 묻는 항목:
- **Framework**: Strands Agents (권장) / LangChain·LangGraph / Google ADK / OpenAI Agents SDK
- **Model provider**: Amazon Bedrock / Anthropic / OpenAI / Gemini
- **Memory**: None (이번 랩은 None)
- **Build type**: CodeZip (기본) / Container

또는 플래그로 한 번에:

```bash
agentcore create \
  --name MyAgent \
  --framework Strands \
  --model-provider Bedrock \
  --memory none \
  --build CodeZip
```

### 생성되는 구조

```
MyAgent/
├── agentcore/
│   ├── agentcore.json      # 프로젝트/리소스 설정 (핵심)
│   ├── aws-targets.json    # 배포 대상 계정·리전
│   └── cdk/                # CDK 인프라 (자동 관리)
└── app/
    └── MyAgent/
        ├── main.py         # 에이전트 진입점
        ├── pyproject.toml  # Python 의존성
        └── ...
```

- `agentcore.json`: 에이전트, 메모리, 게이트웨이, 자격증명 등 모든 리소스 정의.
  `agentcore add` / `agentcore remove`로 관리됨.

## Step 2 — 진입점 코드 살펴보기

`app/MyAgent/main.py`는 대략 다음 형태입니다 (Strands 예시). 핵심은 SDK 3줄입니다.

```python
from strands import Agent, tool
from strands_tools import calculator, current_time

# 1) AgentCore SDK 임포트
from bedrock_agentcore.runtime import BedrockAgentCoreApp

# 2) AgentCore 앱 생성
app = BedrockAgentCoreApp()

agent = Agent(
    system_prompt="You are a helpful assistant.",
    tools=[calculator, current_time],
)

# 3) 진입점 함수 지정 — 에이전트 호출을 이 안에 넣음
@app.entrypoint
def invoke(payload):
    user_message = payload.get("prompt", "")
    result = agent(user_message)
    return result.message

if __name__ == "__main__":
    app.run()
```

> 다른 프레임워크/커스텀 프레임워크를 쓰려면 진입점 함수 안의 에이전트 호출 부분만
> 교체하면 됩니다. AgentCore는 이 entrypoint를 표준 인터페이스로 사용합니다.

## Step 3 — 로컬 테스트

```bash
cd MyAgent
agentcore dev
```

`agentcore dev`가 하는 일:
- Python 가상환경 생성 및 의존성 설치
- 핫 리로드가 가능한 로컬 서버 시작
- 브라우저에 **agent inspector**를 열어 채팅·트레이스 검사·리소스 탐색 가능

유용한 플래그:
- `--no-browser`: 브라우저 대신 터미널 TUI 사용
- `--logs`: 비대화형 모드에서 서버 로그 tail
- `--port <N>`: 포트 고정 (기본 HTTP 8080)

inspector에서 `What time is it?`, `What is 23 * 19?` 등을 입력해 도구 호출이
동작하는지 확인하세요.

## Step 4 — 배포

```bash
agentcore deploy
```

배포 과정:
1. 코드를 zip 아티팩트로 패키징 (또는 `--build Container`면 컨테이너 빌드)
2. CDK로 리소스 합성·프로비저닝
3. 에이전트용 AgentCore Runtime 엔드포인트 생성
4. CloudWatch 로깅·관측성 구성

> 첫 배포는 CDK가 계정을 부트스트랩하느라 몇 분 걸립니다. 이후 배포는 빨라집니다.

변경 사항 미리보기 / 상태 확인:

```bash
agentcore deploy --plan
agentcore status
```

## Step 5 — 호출

```bash
agentcore invoke --prompt "Hello, what can you do?"
```

응답이 돌아오면 첫 에이전트 배포 성공입니다.

## Step 6 — 로그와 트레이스 확인

```bash
agentcore logs                          # 최근 로그 스트리밍
agentcore logs --since 30m --level error
agentcore logs --query "timeout"

agentcore traces list                   # 최근 트레이스 목록
agentcore traces get <trace-id>         # 특정 트레이스 상세
```

## Step 7 — 정리 (중요)

사용량 기반 과금이므로 실습 후 리소스를 정리합니다.

```bash
agentcore remove all
agentcore deploy   # 빈 상태를 감지해 리소스를 테어다운
```

## 체크리스트

- [ ] 프로젝트 스캐폴딩 완료
- [ ] `agentcore dev`로 로컬에서 도구 호출 확인
- [ ] `agentcore deploy` 성공
- [ ] `agentcore invoke`로 응답 수신
- [ ] 로그/트레이스 확인
- [ ] (선택) 리소스 정리

## 반복 루프 (이후 학습의 기본 패턴)

```
app/MyAgent/main.py 수정  →  agentcore dev (로컬 테스트)
        →  agentcore deploy (배포)  →  agentcore invoke (호출)
```

## 다음 랩

→ [lab02-메모리.md](lab02-메모리.md): 에이전트에 메모리를 붙여 대화 맥락을 유지합니다.
