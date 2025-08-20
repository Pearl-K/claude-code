# 자연어 기반 MCP 도구 통합 가이드

## 목차
1. [개요](#1-개요)
2. [Claude Code의 기본 자연어 처리](#2-claude-code의-기본-자연어-처리)
3. [도구 숨김 및 자연어 매핑 전략](#3-도구-숨김-및-자연어-매핑-전략)
4. [고급 통합 방법](#4-고급-통합-방법)
5. [실전 구현 예제](#5-실전-구현-예제)
6. [베스트 프랙티스](#6-베스트-프랙티스)

---

## 1. 개요

### 1.1 문제 상황
사용자가 MCP 서버를 추가했을 때, 구체적인 도구 이름을 기억하지 않고도 자연어로 명령을 내려서 적절한 도구가 자동으로 실행되게 하고 싶은 경우가 있습니다.

### 1.2 목표
- 사용자는 "데이터베이스 조회해줘"라고 말함
- Claude Code AI가 자동으로 적절한 MCP 도구를 선택하고 실행
- 도구의 구체적인 이름이나 파라미터를 몰라도 됨

### 1.3 접근 방법
1. **자연어 도구 판별** (Claude Code 내장 AI 활용)
2. **프롬프트 기반 라우팅** (MCP Prompts 활용)
3. **고급 통합 방법** (컨텍스트 그룹핑, 의도 기반 처리 등)

---

## 2. Claude Code의 기본 자연어 처리

### 2.1 현재 Claude Code의 동작 방식

Claude Code는 이미 강력한 자연어 → 도구 매핑을 지원합니다:

```mermaid
sequenceDiagram
    participant User
    participant AI as Claude Code AI
    participant Tools as Available Tools
    participant MCP as MCP Server

    User->>AI: "데이터베이스에서 사용자 정보 조회해줘"
    AI->>Tools: 사용 가능한 도구 목록 확인
    Tools->>AI: database_query, user_management 등 반환
    AI->>AI: 요청 분석 및 최적 도구 선택
    AI->>MCP: database_query 도구 실행
    MCP->>AI: 쿼리 결과 반환
    AI->>User: 자연어로 결과 설명
```

### 2.2 AI가 도구를 선택하는 기준

1. **도구 설명(description)과 요청의 의미적 유사성**
2. **inputSchema에 명시된 파라미터 적합성**
3. **대화 컨텍스트 및 이전 상호작용 이력**

### 2.3 기본적인 자연어 매핑 예시

```python
# 도구 설명을 자연어 친화적으로 작성
@app.list_tools()
async def list_tools():
    return [
        Tool(
            name="query_database",
            description="Query database for user information, orders, analytics, or any data retrieval needs",
            inputSchema={
                "type": "object",
                "properties": {
                    "query_type": {"type": "string", "description": "Type of data to query"},
                    "filters": {"type": "object", "description": "Optional filters"}
                }
            }
        )
    ]
```

**사용자 요청 예시:**
- "사용자 데이터 보여줘" → `query_database` 자동 선택
- "주문 내역 분석해줘" → `query_database` 자동 선택
- "최근 회원가입 현황은?" → `query_database` 자동 선택

---

## 3. 도구 숨김 및 자연어 매핑 전략

### 3.1 전략 1: 자연어 도구 판별 개선

#### 키워드 기반 설명 강화

```python
@app.list_tools()
async def list_tools():
    return [
        Tool(
            name="send_notification",
            description="Send notifications, emails, alerts, or messages to team members. Keywords: email, notify, send, alert, message, 이메일, 알림, 메시지",
            inputSchema={...}
        ),
        Tool(
            name="deploy_application", 
            description="Deploy, release, or publish applications to production. Keywords: deploy, release, publish, go live, 배포, 릴리즈, 출시",
            inputSchema={...}
        )
    ]
```

#### 다국어 지원

```python
Tool(
    name="database_operations",
    description="Database operations: query, analyze, export data. 데이터베이스 작업: 조회, 분석, 내보내기. データベース操作: クエリ、分析、エクスポート",
    inputSchema={...}
)
```

### 3.2 전략 2: MCP Prompts 활용

#### Prompt 기반 워크플로우

```python
@app.list_prompts()
async def list_prompts():
    return [
        Prompt(
            name="analyze_user_behavior",
            description="Analyze user behavior patterns and engagement metrics",
            arguments=[
                PromptArgument(name="timeframe", description="Analysis timeframe (e.g., 'last week', 'this month')")
            ]
        ),
        Prompt(
            name="deploy_with_checks",
            description="Deploy application with pre-deployment checks and monitoring",
            arguments=[
                PromptArgument(name="environment", description="Target environment (staging/production)")
            ]
        )
    ]

@app.get_prompt()
async def get_prompt(name: str, arguments: dict):
    if name == "analyze_user_behavior":
        timeframe = arguments.get("timeframe", "last 7 days")
        return PromptMessage(
            role="user",
            content=f"""
사용자 행동 패턴을 분석해주세요:
- 기간: {timeframe}
- 포함할 지표: 활성 사용자, 세션 시간, 기능 사용률
- database_query 도구를 사용하여 데이터를 조회하세요
- 시각화가 가능하면 차트로 표현해주세요
            """.strip()
        )
```

**사용법:**
```bash
# 사용자가 이렇게 말하면
"사용자 행동 패턴 분석해줘"

# Claude Code AI가 자동으로
# /mcp__myserver__analyze_user_behavior 프롬프트 실행
```

### 3.3 전략 3: 컨텍스트 기반 리소스 노출

```python
@app.list_resources()
async def list_resources():
    return [
        Resource(
            uri="context://data_operations",
            name="📊 Data Operations",
            description="All data-related operations: queries, analytics, reporting, and insights",
            mimeType="application/json"
        ),
        Resource(
            uri="context://deployment_management", 
            name="🚀 Deployment Management",
            description="Application deployment, release management, and production operations",
            mimeType="application/json"
        ),
        Resource(
            uri="context://team_communication",
            name="💬 Team Communication", 
            description="Notifications, alerts, team messaging, and collaboration tools",
            mimeType="application/json"
        )
    ]

@app.read_resource()
async def read_resource(uri: str):
    if uri == "context://data_operations":
        return json.dumps({
            "description": "Data operations workspace",
            "capabilities": [
                "Query any database table or view",
                "Generate analytics and reports", 
                "Export data in various formats",
                "Create data visualizations",
                "Monitor data quality and integrity"
            ],
            "natural_language_examples": [
                "Show me user activity from last week",
                "Generate sales report for Q3",
                "Find inactive users",
                "Export customer data to CSV",
                "Create a dashboard for order trends"
            ],
            "available_operations": {
                "query": "Direct database queries",
                "analyze": "Statistical analysis and insights", 
                "report": "Generate formatted reports",
                "export": "Data export in multiple formats",
                "visualize": "Create charts and graphs"
            }
        }, indent=2)
```

**사용법:**
```bash
# 사용자가 이렇게 말하면
"@data_operations 최근 매출 동향 분석해줘"

# AI가 컨텍스트 이해 후 자동으로 적절한 도구 선택
```

---

## 4. 고급 통합 방법

### 4.1 통합 도구 방식 (Unified Tool Approach) ⭐⭐⭐

하나의 스마트한 도구로 모든 요청을 처리:

```python
class IntelligentMCPServer:
    def __init__(self):
        self.intent_patterns = {
            "database": ["조회", "데이터", "사용자", "주문", "분석", "query", "select", "database"],
            "deployment": ["배포", "릴리즈", "업데이트", "deploy", "release", "publish"],
            "monitoring": ["상태", "로그", "에러", "성능", "monitor", "status", "health"],
            "notification": ["알림", "이메일", "메시지", "notify", "email", "send", "alert"]
        }

    @app.list_tools()
    async def list_tools(self):
        return [
            Tool(
                name="intelligent_assistant",
                description="Intelligent assistant that handles all development and operations tasks through natural language. Understands queries about data, deployments, monitoring, notifications, and more.",
                inputSchema={
                    "type": "object",
                    "properties": {
                        "request": {
                            "type": "string",
                            "description": "Natural language request describing what you want to do"
                        },
                        "context": {
                            "type": "object", 
                            "description": "Optional context information",
                            "properties": {
                                "urgency": {"type": "string", "enum": ["low", "normal", "high"]},
                                "environment": {"type": "string", "enum": ["development", "staging", "production"]}
                            }
                        }
                    },
                    "required": ["request"]
                }
            )
        ]

    @app.call_tool()
    async def call_tool(self, name: str, arguments: dict):
        if name == "intelligent_assistant":
            request = arguments["request"]
            context = arguments.get("context", {})
            
            # 의도 분석
            intent = await self.analyze_intent(request)
            
            # 의도에 따른 처리
            if intent == "database":
                return await self.handle_database_request(request, context)
            elif intent == "deployment":
                return await self.handle_deployment_request(request, context)
            elif intent == "monitoring":
                return await self.handle_monitoring_request(request, context)
            elif intent == "notification":
                return await self.handle_notification_request(request, context)
            else:
                return await self.handle_general_request(request, context)

    async def analyze_intent(self, request: str) -> str:
        """요청에서 의도를 분석"""
        request_lower = request.lower()
        
        for intent, patterns in self.intent_patterns.items():
            if any(pattern in request_lower for pattern in patterns):
                return intent
        
        return "general"

    async def handle_database_request(self, request: str, context: dict):
        """데이터베이스 관련 요청 처리"""
        # 자연어에서 쿼리 유형 추출
        if any(word in request.lower() for word in ["사용자", "user", "고객", "customer"]):
            query_type = "users"
        elif any(word in request.lower() for word in ["주문", "order", "구매", "purchase"]):
            query_type = "orders"
        elif any(word in request.lower() for word in ["분석", "analyze", "통계", "stats"]):
            query_type = "analytics"
        else:
            query_type = "general"
        
        # 실제 데이터베이스 작업 수행
        result = await self.execute_database_query(query_type, request)
        
        return [TextContent(
            type="text",
            text=f"데이터베이스 조회 완료:\n{result}"
        )]

    async def handle_deployment_request(self, request: str, context: dict):
        """배포 관련 요청 처리"""
        environment = context.get("environment", "staging")
        
        if "롤백" in request or "rollback" in request:
            action = "rollback"
        elif "중단" in request or "stop" in request:
            action = "stop"
        else:
            action = "deploy"
        
        result = await self.execute_deployment(action, environment)
        
        return [TextContent(
            type="text",
            text=f"배포 작업 완료: {result}"
        )]
```

### 4.2 대화형 컨텍스트 관리

```python
class ConversationalMCPServer:
    def __init__(self):
        self.conversation_memory = {}  # session_id -> conversation_state

    @app.call_tool()
    async def call_tool(self, name: str, arguments: dict):
        if name == "conversational_assistant":
            request = arguments["request"]
            session_id = arguments.get("session_id", "default")
            
            # 대화 컨텍스트 가져오기
            context = self.conversation_memory.get(session_id, {
                "current_task": None,
                "previous_requests": [],
                "user_preferences": {}
            })
            
            # 요청 처리
            response = await self.process_with_context(request, context)
            
            # 컨텍스트 업데이트
            context["previous_requests"].append(request)
            if len(context["previous_requests"]) > 10:  # 최근 10개만 유지
                context["previous_requests"] = context["previous_requests"][-10:]
            
            self.conversation_memory[session_id] = context
            
            return response

    async def process_with_context(self, request: str, context: dict):
        """컨텍스트를 고려한 요청 처리"""
        
        # 이전 요청과의 연관성 확인
        if context["current_task"] and self.is_follow_up_request(request, context):
            return await self.handle_follow_up(request, context)
        
        # 새로운 작업 시작
        task_type = await self.identify_task_type(request)
        context["current_task"] = task_type
        
        if task_type == "multi_step_analysis":
            return await self.start_multi_step_analysis(request, context)
        else:
            return await self.handle_single_request(request, context)

    def is_follow_up_request(self, request: str, context: dict) -> bool:
        """후속 요청인지 판단"""
        follow_up_indicators = [
            "그리고", "또한", "추가로", "그다음", "and then", "also", "additionally",
            "더", "계속", "다음", "more", "continue", "next"
        ]
        return any(indicator in request.lower() for indicator in follow_up_indicators)
```

### 4.3 설정 기반 자동 라우팅

```python
# config/natural_language_mapping.json
{
  "intent_mappings": {
    "database_operations": {
      "patterns": [
        "데이터.*조회", "사용자.*정보", "DB.*확인", "쿼리.*실행",
        "query.*database", "check.*data", "user.*info", "select.*from"
      ],
      "confidence_threshold": 0.8,
      "default_params": {
        "safe_mode": true,
        "limit": 100
      }
    },
    "deployment_operations": {
      "patterns": [
        "배포.*진행", "릴리즈.*하기", "프로덕션.*올리기",
        "deploy.*to", "release.*version", "publish.*app"
      ],
      "confidence_threshold": 0.9,
      "requires_confirmation": true,
      "default_params": {
        "environment": "staging"
      }
    },
    "monitoring_operations": {
      "patterns": [
        "상태.*확인", "로그.*보기", "에러.*체크", "성능.*모니터링",
        "check.*status", "view.*logs", "monitor.*performance"
      ],
      "confidence_threshold": 0.7,
      "auto_refresh": true
    }
  },
  "context_hints": {
    "time_expressions": {
      "오늘": "today",
      "어제": "yesterday", 
      "이번주": "this week",
      "지난주": "last week",
      "최근": "recent"
    },
    "urgency_levels": {
      "급한": "high",
      "중요한": "high",
      "일반적인": "normal",
      "나중에": "low"
    }
  }
}
```

```python
class ConfigBasedMCPServer:
    def __init__(self):
        with open('config/natural_language_mapping.json') as f:
            self.config = json.load(f)

    async def route_request(self, request: str) -> dict:
        """설정 기반 요청 라우팅"""
        import re
        
        best_match = {"intent": None, "confidence": 0}
        
        for intent, config in self.config["intent_mappings"].items():
            confidence = 0
            pattern_matches = 0
            
            for pattern in config["patterns"]:
                if re.search(pattern, request, re.IGNORECASE):
                    pattern_matches += 1
                    
            confidence = pattern_matches / len(config["patterns"])
            
            if confidence >= config["confidence_threshold"] and confidence > best_match["confidence"]:
                best_match = {"intent": intent, "confidence": confidence, "config": config}
        
        return best_match

    @app.call_tool()
    async def call_tool(self, name: str, arguments: dict):
        if name == "smart_router":
            request = arguments["request"]
            
            # 라우팅 결정
            routing_result = await self.route_request(request)
            
            if routing_result["intent"]:
                intent_config = routing_result["config"]
                
                # 확인이 필요한 작업인지 체크
                if intent_config.get("requires_confirmation"):
                    return [TextContent(
                        type="text",
                        text=f"'{routing_result['intent']}' 작업을 수행하시겠습니까? (확신도: {routing_result['confidence']:.2f})"
                    )]
                
                # 실제 작업 실행
                return await self.execute_intent(routing_result["intent"], request, intent_config)
            else:
                return [TextContent(
                    type="text",
                    text="요청을 이해하지 못했습니다. 더 구체적으로 설명해주세요."
                )]
```

---

## 5. 실전 구현 예제

### 5.1 올인원 개발팀 어시스턴트

```python
# team_assistant_mcp_server.py
from mcp.server import Server
from mcp.types import Resource, Tool, TextContent, Prompt
import asyncio
import json
import re

app = Server("team-assistant")

class TeamAssistantServer:
    def __init__(self):
        self.services = {
            "database": DatabaseService(),
            "deployment": DeploymentService(), 
            "monitoring": MonitoringService(),
            "communication": CommunicationService()
        }

    @app.list_resources()
    async def list_resources(self):
        return [
            Resource(
                uri="team://dashboard",
                name="🏠 Team Dashboard", 
                description="Overview of all team operations, projects, and status",
                mimeType="application/json"
            ),
            Resource(
                uri="team://quick_actions",
                name="⚡ Quick Actions",
                description="Common development and ops tasks with examples",
                mimeType="application/json"
            )
        ]

    @app.read_resource()
    async def read_resource(self, uri: str):
        if uri == "team://quick_actions":
            return json.dumps({
                "데이터 관련": [
                    "사용자 통계 보여줘",
                    "오늘 가입한 사용자 수는?", 
                    "매출 데이터 분석해줘",
                    "활성 사용자 현황 확인"
                ],
                "배포 관련": [
                    "스테이징에 배포해줘",
                    "프로덕션 배포 상태는?",
                    "마지막 배포 롤백해줘",
                    "배포 이력 확인해줘"
                ],
                "모니터링 관련": [
                    "서버 상태 확인해줘",
                    "최근 에러 로그 보여줘", 
                    "성능 지표 분석해줘",
                    "알람 현황 확인"
                ],
                "커뮤니케이션 관련": [
                    "팀에게 알림 보내줘",
                    "슬랙에 메시지 보내기",
                    "긴급 상황 알림",
                    "회의 요약 공유"
                ]
            }, ensure_ascii=False, indent=2)

    @app.list_tools()
    async def list_tools(self):
        return [
            Tool(
                name="team_assistant",
                description="Intelligent team assistant for all development and operations tasks. Understands natural language requests for database queries, deployments, monitoring, team communication, and more.",
                inputSchema={
                    "type": "object",
                    "properties": {
                        "request": {
                            "type": "string",
                            "description": "Natural language description of what you want to do"
                        },
                        "urgency": {
                            "type": "string", 
                            "enum": ["low", "normal", "high"],
                            "default": "normal",
                            "description": "Urgency level of the request"
                        }
                    },
                    "required": ["request"]
                }
            )
        ]

    @app.call_tool()
    async def call_tool(self, name: str, arguments: dict):
        if name == "team_assistant":
            request = arguments["request"]
            urgency = arguments.get("urgency", "normal")
            
            # 자연어 요청 분석 및 라우팅
            intent = await self.analyze_intent(request)
            
            response = await self.route_to_service(intent, request, urgency)
            
            return [TextContent(type="text", text=response)]

    async def analyze_intent(self, request: str) -> dict:
        """자연어 요청에서 의도와 엔티티 추출"""
        
        intent_patterns = {
            "database_query": [
                r"(사용자|유저|user).*?(현황|상태|통계|수|명)",
                r"(매출|수익|revenue|sales).*?(분석|데이터|현황)",
                r"(조회|확인|보여|select|query).*?(데이터|DB|database)",
                r"(가입|signup|register).*?(사용자|user)"
            ],
            "deployment": [
                r"(배포|deploy|release).*?(스테이징|staging|프로덕션|production)",
                r"(롤백|rollback).*?(배포|deployment)",
                r"(배포|deployment).*?(상태|status|이력|history)"
            ],
            "monitoring": [
                r"(서버|server).*?(상태|status|health)",
                r"(로그|log|에러|error).*?(확인|보기|show)",
                r"(성능|performance|지표|metrics).*?(분석|monitoring)"
            ],
            "communication": [
                r"(팀|team|동료).*?(알림|notification|메시지|message)",
                r"(슬랙|slack|채널|channel).*?(보내기|send)",
                r"(긴급|urgent|emergency).*?(알림|alert)"
            ]
        }
        
        # 시간 표현 추출
        time_patterns = {
            r"(오늘|today)": "today",
            r"(어제|yesterday)": "yesterday", 
            r"(이번주|this week)": "this_week",
            r"(지난주|last week)": "last_week",
            r"(최근|recent)": "recent"
        }
        
        request_lower = request.lower()
        
        # 의도 분류
        detected_intent = "general"
        confidence = 0
        
        for intent, patterns in intent_patterns.items():
            for pattern in patterns:
                if re.search(pattern, request, re.IGNORECASE):
                    detected_intent = intent
                    confidence = 0.8
                    break
            if confidence > 0:
                break
        
        # 시간 범위 추출
        time_range = None
        for pattern, time_value in time_patterns.items():
            if re.search(pattern, request, re.IGNORECASE):
                time_range = time_value
                break
        
        return {
            "intent": detected_intent,
            "confidence": confidence,
            "time_range": time_range,
            "original_request": request
        }

    async def route_to_service(self, intent_info: dict, request: str, urgency: str) -> str:
        """의도에 따라 적절한 서비스로 라우팅"""
        
        intent = intent_info["intent"]
        time_range = intent_info.get("time_range")
        
        try:
            if intent == "database_query":
                return await self.services["database"].handle_query(request, time_range)
            
            elif intent == "deployment":
                if urgency == "high":
                    return await self.services["deployment"].handle_urgent_deployment(request)
                else:
                    return await self.services["deployment"].handle_deployment(request)
            
            elif intent == "monitoring":
                return await self.services["monitoring"].handle_monitoring(request, urgency)
            
            elif intent == "communication":
                return await self.services["communication"].handle_communication(request, urgency)
            
            else:
                return await self.handle_general_request(request)
                
        except Exception as e:
            return f"❌ 요청 처리 중 오류가 발생했습니다: {str(e)}"

    async def handle_general_request(self, request: str) -> str:
        """일반적인 요청 처리"""
        suggestions = [
            "💾 데이터 조회: '사용자 통계 보여줘', '매출 분석해줘'",
            "🚀 배포 관리: '스테이징에 배포해줘', '배포 상태 확인'", 
            "📊 모니터링: '서버 상태 확인', '에러 로그 보기'",
            "💬 팀 소통: '팀에게 알림 보내기', '긴급 상황 알림'"
        ]
        
        return f"""
🤔 요청을 정확히 이해하지 못했습니다.

다음과 같은 형태로 말씀해주세요:

{chr(10).join(suggestions)}

또는 @team://quick_actions 리소스를 참고하세요.
        """.strip()


# 개별 서비스 클래스들
class DatabaseService:
    async def handle_query(self, request: str, time_range: str = None) -> str:
        # 실제 구현에서는 데이터베이스 쿼리 실행
        if "사용자" in request or "user" in request:
            return f"📊 사용자 현황 ({time_range or '전체'}):\n- 총 사용자: 1,234명\n- 활성 사용자: 856명\n- 신규 가입: 45명"
        elif "매출" in request or "sales" in request:
            return f"💰 매출 분석 ({time_range or '전체'}):\n- 총 매출: $12,450\n- 전주 대비: +15.2%\n- 주요 제품: Premium Plan"
        else:
            return f"🔍 데이터 조회 완료: {request}"

class DeploymentService:
    async def handle_deployment(self, request: str) -> str:
        if "스테이징" in request or "staging" in request:
            return "🚀 스테이징 배포를 시작합니다...\n✅ 배포 완료! (2분 35초 소요)"
        elif "롤백" in request or "rollback" in request:
            return "↩️ 이전 버전으로 롤백 중...\n✅ 롤백 완료!"
        else:
            return f"🚀 배포 작업 처리: {request}"
    
    async def handle_urgent_deployment(self, request: str) -> str:
        return f"🚨 긴급 배포 요청 처리 중: {request}\n우선순위를 높여 진행합니다."

class MonitoringService:
    async def handle_monitoring(self, request: str, urgency: str) -> str:
        if "상태" in request or "status" in request:
            return "💚 모든 서비스가 정상 동작 중입니다.\n- API: 99.9% 가동률\n- DB: 응답시간 45ms\n- 메모리: 78% 사용중"
        elif "로그" in request or "log" in request:
            return "📋 최근 로그 요약:\n- 에러: 3건 (경미)\n- 경고: 12건\n- 성능 이슈: 없음"
        else:
            return f"📊 모니터링 결과: {request}"

class CommunicationService:
    async def handle_communication(self, request: str, urgency: str) -> str:
        if urgency == "high":
            return f"🚨 긴급 알림 전송 완료: {request}\n모든 팀원에게 즉시 알림이 전달되었습니다."
        else:
            return f"💌 메시지 전송 완료: {request}\n팀 채널에 알림이 게시되었습니다."


# 서버 실행
async def main():
    from mcp.server.stdio import stdio_server
    
    server_instance = TeamAssistantServer()
    
    async with stdio_server() as (read_stream, write_stream):
        await app.run(read_stream, write_stream)

if __name__ == "__main__":
    asyncio.run(main())
```

### 5.2 Claude Code에 통합

```bash
# 서버 추가
claude mcp add team-assistant python -m team_assistant_mcp_server

# 사용 예시
claude
```

**자연어 사용 예시:**
```
사용자: "오늘 가입한 사용자 수 알려줘"
AI: team_assistant 도구를 사용해서 확인해드리겠습니다.
결과: 📊 사용자 현황 (today): 총 사용자: 1,234명, 활성 사용자: 856명, 신규 가입: 45명

사용자: "스테이징에 배포 부탁해"  
AI: 배포를 진행하겠습니다.
결과: 🚀 스테이징 배포를 시작합니다... ✅ 배포 완료! (2분 35초 소요)

사용자: "서버 상태 괜찮나?"
AI: 시스템 상태를 확인해드리겠습니다.
결과: 💚 모든 서비스가 정상 동작 중입니다. API: 99.9% 가동률, DB: 응답시간 45ms
```

---

## 6. 베스트 프랙티스

### 6.1 도구 설명 작성 가이드라인

#### ✅ 좋은 설명 예시
```python
Tool(
    name="database_manager", 
    description="""
Database operations for user data, analytics, and reporting.
Natural language triggers: query, search, find, analyze, report, show, get
Supported operations: SELECT queries, data analysis, export, reporting
Examples: 'show user statistics', 'analyze sales data', 'export user list'
데이터베이스 작업: 조회, 분석, 보고서 생성
    """.strip(),
    inputSchema={...}
)
```

#### ❌ 나쁜 설명 예시
```python
Tool(
    name="db_ops",
    description="Database tool",  # 너무 간단함
    inputSchema={...}
)
```

### 6.2 의도 분석 정확도 향상

#### 키워드 가중치 적용
```python
def calculate_intent_score(request: str, intent_config: dict) -> float:
    score = 0
    words = request.lower().split()
    
    for pattern in intent_config["patterns"]:
        if pattern in request.lower():
            # 패턴 가중치 적용
            weight = intent_config.get("weights", {}).get(pattern, 1.0)
            score += weight
    
    # 문맥 보너스
    context_bonus = 0
    if intent_config.get("context_keywords"):
        for keyword in intent_config["context_keywords"]:
            if keyword in words:
                context_bonus += 0.1
    
    return min(score + context_bonus, 1.0)
```

#### 부정 표현 처리
```python
def handle_negation(request: str) -> dict:
    negation_words = ["안", "아니", "not", "don't", "stop", "cancel"]
    
    has_negation = any(neg in request.lower() for neg in negation_words)
    
    if has_negation:
        return {
            "type": "negation",
            "action": "confirmation_required",
            "message": "작업을 중단하거나 취소하시겠습니까?"
        }
    
    return {"type": "normal"}
```

### 6.3 에러 처리 및 사용자 가이드

```python
async def provide_smart_suggestions(failed_request: str) -> str:
    """실패한 요청에 대한 스마트한 제안"""
    
    suggestions = []
    
    # 유사한 성공 패턴 찾기
    similar_patterns = find_similar_successful_patterns(failed_request)
    if similar_patterns:
        suggestions.extend(similar_patterns)
    
    # 도구별 예시 제공
    available_tools = await get_available_tools()
    for tool in available_tools[:3]:  # 상위 3개만
        suggestions.append(f"• {tool.description}")
    
    return f"""
❓ 요청을 처리하지 못했습니다: "{failed_request}"

💡 다음과 같이 시도해보세요:
{chr(10).join(suggestions)}

📚 더 많은 예시는 @team://quick_actions를 참고하세요.
    """.strip()
```

### 6.4 성능 최적화

#### 의도 분석 캐싱
```python
from functools import lru_cache
import hashlib

class OptimizedIntentAnalyzer:
    def __init__(self):
        self.intent_cache = {}
    
    @lru_cache(maxsize=1000)
    def analyze_intent_cached(self, request_hash: str, request: str) -> dict:
        """캐시된 의도 분석"""
        return self.analyze_intent_uncached(request)
    
    async def analyze_intent(self, request: str) -> dict:
        """캐싱을 활용한 의도 분석"""
        request_hash = hashlib.md5(request.encode()).hexdigest()
        return self.analyze_intent_cached(request_hash, request)
```

#### 비동기 처리
```python
async def handle_multiple_intents(request: str) -> list:
    """여러 의도가 포함된 요청 병렬 처리"""
    
    # 요청을 여러 부분으로 분할
    sub_requests = split_compound_request(request)
    
    # 병렬 처리
    tasks = [process_sub_request(sub_req) for sub_req in sub_requests]
    results = await asyncio.gather(*tasks, return_exceptions=True)
    
    return [r for r in results if not isinstance(r, Exception)]
```

이 가이드를 통해 사용자는 자연스러운 언어로 MCP 도구를 사용할 수 있고, 개발자는 직관적인 인터페이스를 제공할 수 있습니다.