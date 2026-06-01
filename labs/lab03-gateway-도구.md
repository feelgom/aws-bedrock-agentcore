# Lab 03 — Gateway로 도구 연동 (Gateway)

> **목표**: 기존 Lambda 함수를 AgentCore Gateway를 통해 MCP 호환 도구로 변환하고,
> 에이전트가 이를 호출하게 한다.
> **다루는 서비스**: AgentCore Gateway
> **예상 시간**: 90분

## 배경

**AgentCore Gateway**는 기존 API·Lambda·서비스를 **MCP(Model Context Protocol)
호환 도구**로 변환하여, 코드 재작성 없이 에이전트가 사용할 수 있게 해줍니다.
기존 MCP 서버에 직접 연결할 수도 있습니다.

### 지원하는 타겟 유형

| 타겟 유형 | 설명 |
| --- | --- |
| **Lambda** | Lambda 함수 ARN + 툴 스키마로 도구 노출 |
| **OpenAPI** | OpenAPI 스펙으로 정의된 REST API |
| **Smithy** | Smithy 모델 정의 |
| **HTTP / MCP server** | HTTP 런타임 또는 외부 MCP 서버 URL 직접 연결 |

Gateway는 이렇게 노출된 도구를 단일 엔드포인트로 모아 에이전트에 제공합니다.
Slack, Salesforce, JIRA, Zoom 같은 인기 통합도 연결할 수 있습니다.

## 사전 조건

- [Lab 01](lab01-첫-에이전트.md) 완료
- 도구로 노출할 Lambda 함수 (없으면 Step 1에서 간단히 생성)

## Step 1 — 도구로 쓸 Lambda 준비

간단한 주문 조회 Lambda를 예로 듭니다. (실제로는 콘솔/CDK/SAM 등으로 배포)

```python
# get_orders Lambda — 고객 ID로 주문 조회
def lambda_handler(event, context):
    customer_id = event.get("customer_id")
    if customer_id == 123:
        return {
            "orders": [{
                "order_id": 1234,
                "items": ["smartphone", "USB-C charger", "black cover"],
                "date": "20250607",
            }]
        }
    return {"message": "no order found"}
```

배포 후 함수 ARN을 메모해 둡니다: `arn:aws:lambda:<region>:<account>:function:get_orders`

## Step 2 — Gateway 추가

```bash
cd MyAgent
agentcore add gateway
agentcore deploy
```

`agentcore.json`에 Gateway 리소스가 추가됩니다.

## Step 3 — Lambda 타겟 등록 (툴 스키마 정의)

Lambda 타겟은 **Lambda ARN + 툴 스키마**가 필요합니다. 툴 스키마는 도구 이름,
설명, 입력 파라미터를 정의합니다.

### 방법 A — AgentCore CLI

```bash
agentcore add gateway   # 메뉴에서 Lambda target 선택, ARN과 스키마 입력
```

### 방법 B — Python SDK

```python
from bedrock_agentcore_starter_toolkit import GatewayClient

client = GatewayClient()

client.create_gateway_target(
    gateway_id="<your-gateway-id>",
    name="order-tools",
    target_type="lambda",
    lambda_arn="arn:aws:lambda:us-east-1:123456789012:function:get_orders",
    tool_schema=[
        {
            "name": "get_orders",
            "description": "Get orders for a given customer ID",
            "inputSchema": {
                "type": "object",
                "properties": {
                    "customer_id": {
                        "type": "integer",
                        "description": "The customer's numeric ID",
                    }
                },
                "required": ["customer_id"],
            },
        }
    ],
)
```

> 툴 스키마의 `name`/`description`/`inputSchema`가 모델이 도구를 언제·어떻게
> 호출할지 판단하는 근거가 됩니다. 명확하게 작성하세요.

## Step 4 — 에이전트에서 Gateway 도구 사용

에이전트 코드에서 Gateway 엔드포인트를 MCP 도구 소스로 연결합니다. Strands 예시:

```python
from strands import Agent
from strands.tools.mcp import MCPClient

# Gateway 엔드포인트를 MCP 서버로 연결
gateway_url = "https://<gateway-id>.gateway.bedrock-agentcore.<region>.amazonaws.com/mcp"
mcp_client = MCPClient(gateway_url)  # 인증은 Identity/토큰으로 처리

agent = Agent(
    system_prompt="고객 주문 문의를 돕는 어시스턴트입니다.",
    tools=mcp_client.list_tools(),   # Gateway가 노출한 도구 목록
)
```

> 실제 연결 코드는 프레임워크·SDK 버전에 따라 다릅니다. 공식 샘플의 Gateway
> 예제를 참고하세요.

## Step 5 — 테스트

```bash
agentcore dev
# inspector에서:  "customer 123의 주문을 알려줘"
```

에이전트가 `get_orders` 도구를 호출하고 주문 정보를 반환하면 성공입니다.
트레이스에서 도구 호출 단계를 확인하세요.

```bash
agentcore traces list
agentcore traces get <trace-id>
```

## 체크리스트

- [ ] 도구로 노출할 Lambda 준비
- [ ] Gateway 추가 및 배포
- [ ] Lambda 타겟 + 툴 스키마 등록
- [ ] 에이전트가 Gateway 도구를 호출함을 확인
- [ ] 트레이스에서 도구 호출 단계 검사

## 참고

- [Define the gateway target configuration](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-add-target-api-target-config.html)
- [Gateway 개요](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html)

## 다음 랩

→ [lab04-빌트인-도구.md](lab04-빌트인-도구.md): Code Interpreter와 Browser 빌트인 도구를 사용합니다.
