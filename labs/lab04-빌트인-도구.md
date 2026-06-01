# Lab 04 — 빌트인 도구 (Code Interpreter & Browser)

> **목표**: 에이전트가 격리된 샌드박스에서 코드를 실행하고(Code Interpreter),
> 관리형 브라우저로 웹과 상호작용하게(Browser) 한다.
> **다루는 서비스**: AgentCore Code Interpreter, AgentCore Browser
> **예상 시간**: 60~90분

## 배경

AgentCore는 에이전트의 능력을 확장하는 빌트인 도구를 제공합니다.

| 도구 | 설명 | 대표 용도 |
| --- | --- | --- |
| **Code Interpreter** | 격리된 샌드박스에서 코드 실행 (Python/JS/TS) | 계산, 데이터 분석, 시각화 |
| **Browser** | 클라우드 기반 관리형 브라우저 런타임 | 폼 입력, 사이트 탐색, 정보 추출 |

### 네트워크 모드 (공통)

| 모드 | 설명 |
| --- | --- |
| `sandbox` | 외부 네트워크 차단, 가장 안전 |
| `public` | 관리형 인터넷 액세스 |
| `VPC` | 고객 VPC 내 리소스 접근 |

Code Interpreter 기본 실행 시간은 최대 15분이며 최대 8시간까지 연장 가능합니다.

---

## Part A — Code Interpreter

### 사전 조건

- Python 3.10+, AWS 자격증명
- Code Interpreter 액션에 대한 IAM 권한
- 지원 모델 액세스 (예: Claude Sonnet 4.0)

### 접근 방식 두 가지

1. **Strands 프레임워크 사용** — 개발이 단순
2. **SDK / boto3 직접 사용** — 세션·실행에 대한 세밀한 제어

### Strands로 사용하는 예시

```python
from strands import Agent
from bedrock_agentcore.tools.code_interpreter import CodeInterpreterTool

code_tool = CodeInterpreterTool(
    name="python-sandbox",
    network_mode="sandbox",     # sandbox | public | vpc
    language="python",
)

agent = Agent(
    system_prompt="데이터 분석을 돕는 어시스턴트입니다. 계산은 코드로 수행하세요.",
    tools=[code_tool],
)

result = agent("1부터 100까지 소수의 합을 계산해줘.")
print(result.message)
```

### SDK(boto3)로 직접 제어하는 예시

```python
import boto3

client = boto3.client("bedrock-agentcore")

# 1) 세션 시작
session = client.start_code_interpreter_session(
    codeInterpreterIdentifier="aws.codeinterpreter.v1",
    name="analysis-session",
)
session_id = session["sessionId"]

# 2) 코드 실행
resp = client.invoke_code_interpreter(
    codeInterpreterIdentifier="aws.codeinterpreter.v1",
    sessionId=session_id,
    arguments={
        "language": "python",
        "code": "print(sum(i for i in range(2,101) if all(i%j for j in range(2,i))))",
    },
)
for event in resp["stream"]:
    print(event)

# 3) 세션 종료
client.stop_code_interpreter_session(
    codeInterpreterIdentifier="aws.codeinterpreter.v1",
    sessionId=session_id,
)
```

### 검증

- [ ] 에이전트가 코드 실행으로 정확한 계산 결과를 반환
- [ ] 샌드박스 모드에서 외부 네트워크가 차단됨을 확인

---

## Part B — Browser

### 사용 예시 (Strands + 브라우저 자동화 프레임워크)

Browser 도구는 Playwright, BrowserUse 같은 자동화 프레임워크와 함께 동작합니다.

```python
from strands import Agent
from bedrock_agentcore.tools.browser import BrowserTool

browser_tool = BrowserTool(
    name="web-browser",
    network_mode="public",   # 웹 접근이 필요하므로 public
)

agent = Agent(
    system_prompt="웹에서 정보를 찾아 요약하는 어시스턴트입니다.",
    tools=[browser_tool],
)

result = agent("example.com 페이지의 제목을 알려줘.")
print(result.message)
```

### 검증

- [ ] 에이전트가 브라우저로 페이지를 열고 정보를 추출
- [ ] 트레이스에서 브라우저 도구 호출 단계 확인

---

## 통합 아이디어

Code Interpreter + Browser를 결합하면 "웹에서 데이터를 수집(Browser) → 코드로
집계·시각화(Code Interpreter)"하는 리서치 에이전트를 만들 수 있습니다.

## 참고

- [Get started with AgentCore Code Interpreter](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/code-interpreter-getting-started.html)
- [Browser tool](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/browser-tool.html)

## 다음 랩

→ [lab05-identity-observability.md](lab05-identity-observability.md): 인증과 관측성을 다룹니다.
