# Lab 02 — 메모리 붙이기 (Memory)

> **목표**: 에이전트에 단기/장기 메모리를 추가하여 대화 맥락을 유지하고,
> 메모리 전략으로 장기 메모리를 추출한다.
> **다루는 서비스**: AgentCore Memory
> **예상 시간**: 60분

## 배경

**AgentCore Memory**는 두 종류의 메모리를 제공합니다.

| 종류 | 설명 | 용도 |
| --- | --- | --- |
| **단기(short-term)** | 한 세션 안의 원시 이벤트(멀티턴 대화) 저장 | 같은 대화 내 맥락 유지 |
| **장기(long-term)** | 세션을 넘어 지속, 전략으로 추출된 메모리 | 사용자 선호·과거 경험 학습, 에이전트 간 공유 |

핵심 개념:
- **이벤트 보존 기간**: 최대 365일 설정 가능 (단기 메모리용)
- **메모리 전략(strategy)**: 원시 이벤트를 장기 메모리로 가공하는 규칙
  - `USER_PREFERENCE`: 사용자 선호 추출
  - 세션 요약(summarization)
- **전략이 없으면** 단기 메모리(원시 이벤트)만 저장됩니다.
- **중요**: 전략이 ACTIVE 된 *이후* 저장된 대화만 장기 메모리로 추출됩니다.
- 메모리는 사용 전 **ACTIVE** 상태가 되어야 합니다.

## 사전 조건

- [Lab 01](lab01-첫-에이전트.md) 완료 (배포 가능한 에이전트 프로젝트)

## Step 1 — 메모리 추가

방법 A — CLI로 프로젝트에 메모리 리소스 추가:

```bash
cd MyAgent
agentcore add memory
```

마법사에서 단기만 / 단기+장기를 선택합니다. 이 명령은 `agentcore.json`에 메모리
리소스 설정을 스캐폴딩합니다.

방법 B — 처음 만들 때부터 포함:

```bash
agentcore create --name MyAgent --framework Strands \
  --model-provider Bedrock --memory long-and-short
```

추가 후 배포하여 프로비저닝:

```bash
agentcore deploy
```

## Step 2 — 단기 메모리로 멀티턴 대화

단기 메모리가 붙으면 같은 세션 안에서 이전 발화를 기억합니다.

```bash
# 같은 세션 ID로 연속 호출 (CLI가 세션을 관리)
agentcore invoke --prompt "내 이름은 Andrew야."
agentcore invoke --prompt "내 이름이 뭐라고 했지?"
```

두 번째 응답에서 "Andrew"를 기억하면 단기 메모리가 동작하는 것입니다.

> 로컬 `agentcore dev`의 inspector에서도 멀티턴 대화로 확인할 수 있습니다.

## Step 3 — 장기 메모리 전략 활성화

장기 메모리는 전략을 추가해 활성화합니다. CLI/TUI로 메모리 생성·수정 시
전략을 지정하거나, SDK의 `update_memory`로 기존 메모리에 추가합니다.

SDK(boto3 / Python) 예시 — 전략 추가:

```python
import boto3

client = boto3.client("bedrock-agentcore-control")

client.update_memory(
    memoryId="<your-memory-id>",
    memoryStrategies=[
        {"userPreferenceMemoryStrategy": {"name": "user-prefs"}},
        {"summaryMemoryStrategy": {"name": "session-summary"}},
    ],
)
```

> 전략이 ACTIVE 된 이후의 대화만 장기 메모리로 추출됩니다. 따라서 전략을 먼저
> 활성화한 뒤 대화를 진행해야 합니다.

## Step 4 — 장기 메모리 검증

전략 활성화 후 새 세션에서 대화하고, 다른 세션에서도 선호가 유지되는지 확인합니다.

```bash
# 세션 1: 선호 알려주기
agentcore invoke --prompt "나는 항상 답변을 한국어로 받고 싶어."

# (전략이 대화를 처리할 시간을 잠깐 둔 뒤)
# 세션 2(새 세션): 선호가 기억되는지 확인
agentcore invoke --prompt "오늘 날씨에 대해 설명해줘."
```

장기 메모리가 동작하면 새 세션에서도 한국어 선호가 반영됩니다.

## 메모리 설정 시 고려사항

- **이벤트 보존 기간**: 단기 메모리를 얼마나 오래 보관할지 (최대 365일)
- **암호화**: 기본 암호화 또는 고객 관리형 KMS 키 선택 가능
- **전략 선택**: 사용 사례에 맞는 전략(선호 추출/요약) 구성
- **에이전트 간 공유**: 메모리 스토어를 여러 에이전트가 공유 가능

## 체크리스트

- [ ] 프로젝트에 메모리 추가 및 배포
- [ ] 단기 메모리로 멀티턴 대화에서 맥락 유지 확인
- [ ] 장기 메모리 전략(USER_PREFERENCE / summary) 활성화
- [ ] 새 세션에서 장기 메모리 반영 확인

## 참고

- [Create an AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory-create-a-memory-store.html)
- [Enable long-term memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/long-term-enabling-long-term-memory.html)

## 다음 랩

→ [lab03-gateway-도구.md](lab03-gateway-도구.md): Lambda/API를 MCP 도구로 변환해 붙입니다.
