# Claude Code MCP 개발 가이드

## 목차
1. [MCP 개발 개요](#1-mcp-개발-개요)
2. [MCP 서버 개발](#2-mcp-서버-개발)
3. [Claude Code와 MCP 통합](#3-claude-code와-mcp-통합)
4. [실전 개발 예제](#4-실전-개발-예제)
5. [베스트 프랙티스](#5-베스트-프랙티스)
6. [트러블슈팅](#6-트러블슈팅)

---

## 1. MCP 개발 개요

### 1.1 MCP (Model Context Protocol)란?

MCP는 AI 애플리케이션과 데이터 소스 간의 표준화된 연결을 제공하는 프로토콜입니다. Claude Code는 MCP 클라이언트로 동작하며, 다양한 MCP 서버와 연결하여 기능을 확장할 수 있습니다.

### 1.2 MCP 아키텍처 이해

```
Claude Code (MCP Client) ←→ MCP Protocol ←→ MCP Server ←→ External Services
```

**주요 개념:**
- **Resources**: 데이터나 콘텐츠 (파일, 데이터베이스 레코드 등)
- **Tools**: 실행 가능한 함수 (API 호출, 계산 등)
- **Prompts**: 재사용 가능한 프롬프트 템플릿

### 1.3 MCP 서버 타입

1. **Local Stdio Servers**: 로컬 프로세스로 실행
2. **Remote HTTP/SSE Servers**: 원격 서버로 HTTP 또는 SSE 통신
3. **Desktop Extensions (DXT)**: 패키지화된 설치형 확장

---

## 2. MCP 서버 개발

### 2.1 개발 환경 설정

#### Python MCP 서버 개발
```bash
# MCP Python SDK 설치
pip install mcp

# 프로젝트 구조
my-mcp-server/
├── src/
│   └── my_server/
│       ├── __init__.py
│       └── server.py
├── pyproject.toml
└── README.md
```

#### Node.js MCP 서버 개발
```bash
# MCP Node.js SDK 설치
npm install @modelcontextprotocol/sdk

# 프로젝트 구조
my-mcp-server/
├── src/
│   └── index.ts
├── package.json
├── tsconfig.json
└── README.md
```

### 2.2 Python MCP 서버 기본 구조

```python
# src/my_server/server.py
from mcp.server import Server
from mcp.types import Resource, Tool, TextContent, CallToolRequestParams
import asyncio

app = Server("my-server")

@app.list_resources()
async def list_resources():
    """사용 가능한 리소스 목록 반환"""
    return [
        Resource(
            uri="resource://my-data",
            name="My Data",
            description="Example data resource",
            mimeType="text/plain"
        )
    ]

@app.read_resource()
async def read_resource(uri: str) -> str:
    """리소스 내용 읽기"""
    if uri == "resource://my-data":
        return "Example data content"
    raise ValueError(f"Unknown resource: {uri}")

@app.list_tools()
async def list_tools():
    """사용 가능한 도구 목록 반환"""
    return [
        Tool(
            name="calculate",
            description="Perform basic calculations",
            inputSchema={
                "type": "object",
                "properties": {
                    "expression": {"type": "string", "description": "Math expression to evaluate"}
                },
                "required": ["expression"]
            }
        )
    ]

@app.call_tool()
async def call_tool(name: str, arguments: dict):
    """도구 실행"""
    if name == "calculate":
        expression = arguments.get("expression", "")
        try:
            result = eval(expression)  # 실제 구현에서는 안전한 계산기 사용
            return [TextContent(type="text", text=str(result))]
        except Exception as e:
            return [TextContent(type="text", text=f"Error: {str(e)}")]
    
    raise ValueError(f"Unknown tool: {name}")

async def main():
    from mcp.server.stdio import stdio_server
    async with stdio_server() as (read_stream, write_stream):
        await app.run(read_stream, write_stream)

if __name__ == "__main__":
    asyncio.run(main())
```

### 2.3 Node.js MCP 서버 기본 구조

```typescript
// src/index.ts
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import {
  CallToolRequestSchema,
  ListResourcesRequestSchema,
  ListToolsRequestSchema,
  ReadResourceRequestSchema,
} from "@modelcontextprotocol/sdk/types.js";

class MyMCPServer {
  private server: Server;

  constructor() {
    this.server = new Server(
      {
        name: "my-server",
        version: "1.0.0",
      },
      {
        capabilities: {
          resources: {},
          tools: {},
        },
      }
    );

    this.setupHandlers();
  }

  private setupHandlers() {
    // 리소스 목록
    this.server.setRequestHandler(ListResourcesRequestSchema, async () => ({
      resources: [
        {
          uri: "resource://my-data",
          name: "My Data",
          description: "Example data resource",
          mimeType: "text/plain",
        },
      ],
    }));

    // 리소스 읽기
    this.server.setRequestHandler(ReadResourceRequestSchema, async (request) => {
      const { uri } = request.params;
      if (uri === "resource://my-data") {
        return {
          contents: [
            {
              uri,
              mimeType: "text/plain",
              text: "Example data content",
            },
          ],
        };
      }
      throw new Error(`Resource not found: ${uri}`);
    });

    // 도구 목록
    this.server.setRequestHandler(ListToolsRequestSchema, async () => ({
      tools: [
        {
          name: "calculate",
          description: "Perform basic calculations",
          inputSchema: {
            type: "object",
            properties: {
              expression: {
                type: "string",
                description: "Math expression to evaluate",
              },
            },
            required: ["expression"],
          },
        },
      ],
    }));

    // 도구 실행
    this.server.setRequestHandler(CallToolRequestSchema, async (request) => {
      const { name, arguments: args } = request.params;
      if (name === "calculate") {
        try {
          // 실제 구현에서는 안전한 계산기 사용
          const result = eval(args.expression);
          return {
            content: [
              {
                type: "text",
                text: String(result),
              },
            ],
          };
        } catch (error) {
          return {
            content: [
              {
                type: "text",
                text: `Error: ${error}`,
              },
            ],
            isError: true,
          };
        }
      }
      throw new Error(`Tool not found: ${name}`);
    });
  }

  async run() {
    const transport = new StdioServerTransport();
    await this.server.connect(transport);
  }
}

const server = new MyMCPServer();
server.run().catch(console.error);
```

### 2.4 서버 설정 파일

#### Python pyproject.toml
```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "my-mcp-server"
version = "1.0.0"
description = "My MCP Server"
dependencies = ["mcp"]

[project.scripts]
my-mcp-server = "my_server.server:main"
```

#### Node.js package.json
```json
{
  "name": "my-mcp-server",
  "version": "1.0.0",
  "type": "module",
  "main": "dist/index.js",
  "bin": {
    "my-mcp-server": "dist/index.js"
  },
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js"
  },
  "dependencies": {
    "@modelcontextprotocol/sdk": "latest"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "@types/node": "^20.0.0"
  }
}
```

---

## 3. Claude Code와 MCP 통합

### 3.1 로컬 MCP 서버 추가

```bash
# Python 서버 추가
claude mcp add my-python-server python -m my_server.server

# Node.js 서버 추가  
claude mcp add my-node-server npx my-mcp-server

# 설치된 패키지로 서버 추가
claude mcp add calculator-server python -m calculator_mcp_server

# 서버 목록 확인
claude mcp list

# 서버 제거
claude mcp remove my-python-server
```

### 3.2 프로젝트 수준 MCP 구성

#### .mcp.json 파일 생성
```json
{
  "mcpServers": {
    "database": {
      "command": "python",
      "args": ["-m", "database_mcp_server"],
      "env": {
        "DATABASE_URL": "postgresql://localhost:5432/mydb"
      }
    },
    "monitoring": {
      "command": "npx",
      "args": ["@company/monitoring-mcp-server"],
      "timeout": 30000
    },
    "file-system": {
      "command": "python",
      "args": ["-m", "filesystem_mcp"],
      "env": {
        "ALLOWED_PATHS": "/workspace,/tmp"
      }
    }
  }
}
```

### 3.3 원격 MCP 서버 구성

```bash
# 원격 HTTP 서버 추가
claude mcp add remote-api https://api.example.com/mcp

# OAuth를 사용하는 원격 서버
claude mcp add github-server https://mcp.github.com

# SSE 기반 서버
claude mcp add realtime-server sse://streaming.example.com/mcp
```

### 3.4 리소스 및 도구 사용

```bash
# Claude Code에서 사용
claude

# 대화 중에서:
# @ 멘션으로 리소스 참조
"@database:users 테이블의 구조를 분석해줘"

# 슬래시 명령으로 프롬프트 실행
"/mcp__database__analyze-query SELECT * FROM users"

# 자연어로 도구 사용 요청
"calculate 도구를 사용해서 (15 + 25) * 3을 계산해줘"
```

---

## 4. 실전 개발 예제

### 4.1 데이터베이스 MCP 서버

```python
# database_mcp_server/server.py
import asyncio
import sqlite3
from mcp.server import Server
from mcp.types import Resource, Tool, TextContent

app = Server("database-server")

# 데이터베이스 연결 설정
DB_PATH = "example.db"

@app.list_resources()
async def list_resources():
    """데이터베이스 테이블을 리소스로 노출"""
    conn = sqlite3.connect(DB_PATH)
    cursor = conn.cursor()
    cursor.execute("SELECT name FROM sqlite_master WHERE type='table';")
    tables = cursor.fetchall()
    conn.close()
    
    return [
        Resource(
            uri=f"sqlite://table/{table[0]}",
            name=f"Table: {table[0]}",
            description=f"Database table {table[0]}",
            mimeType="application/json"
        )
        for table in tables
    ]

@app.read_resource()
async def read_resource(uri: str):
    """테이블 데이터를 JSON으로 반환"""
    if uri.startswith("sqlite://table/"):
        table_name = uri.split("/")[-1]
        conn = sqlite3.connect(DB_PATH)
        cursor = conn.cursor()
        
        # 테이블 구조
        cursor.execute(f"PRAGMA table_info({table_name});")
        columns = cursor.fetchall()
        
        # 데이터 샘플 (최대 10개)
        cursor.execute(f"SELECT * FROM {table_name} LIMIT 10;")
        rows = cursor.fetchall()
        conn.close()
        
        result = {
            "table": table_name,
            "columns": [col[1] for col in columns],
            "sample_data": rows
        }
        return json.dumps(result, indent=2)
    
    raise ValueError(f"Unknown resource: {uri}")

@app.list_tools()
async def list_tools():
    """SQL 실행 도구 제공"""
    return [
        Tool(
            name="execute_query",
            description="Execute SQL query on the database",
            inputSchema={
                "type": "object",
                "properties": {
                    "query": {"type": "string", "description": "SQL query to execute"},
                    "read_only": {"type": "boolean", "default": True, "description": "Whether this is a read-only query"}
                },
                "required": ["query"]
            }
        )
    ]

@app.call_tool()
async def call_tool(name: str, arguments: dict):
    """SQL 쿼리 실행"""
    if name == "execute_query":
        query = arguments["query"]
        read_only = arguments.get("read_only", True)
        
        if not read_only:
            return [TextContent(type="text", text="Write operations are not allowed for security reasons")]
        
        try:
            conn = sqlite3.connect(DB_PATH)
            cursor = conn.cursor()
            cursor.execute(query)
            results = cursor.fetchall()
            columns = [description[0] for description in cursor.description] if cursor.description else []
            conn.close()
            
            if results:
                result_text = f"Columns: {', '.join(columns)}\n"
                result_text += "\n".join([str(row) for row in results])
            else:
                result_text = "No results returned"
                
            return [TextContent(type="text", text=result_text)]
            
        except Exception as e:
            return [TextContent(type="text", text=f"Database error: {str(e)}")]
    
    raise ValueError(f"Unknown tool: {name}")
```

### 4.2 Git 작업 MCP 서버

```python
# git_mcp_server/server.py
import asyncio
import subprocess
import json
from mcp.server import Server
from mcp.types import Resource, Tool, TextContent

app = Server("git-server")

@app.list_resources()
async def list_resources():
    """Git 정보를 리소스로 노출"""
    return [
        Resource(
            uri="git://status",
            name="Git Status",
            description="Current git repository status",
            mimeType="text/plain"
        ),
        Resource(
            uri="git://log",
            name="Git Log",
            description="Recent commit history",
            mimeType="text/plain"
        ),
        Resource(
            uri="git://branches",
            name="Git Branches",
            description="Available branches",
            mimeType="application/json"
        )
    ]

@app.read_resource()
async def read_resource(uri: str):
    """Git 정보 조회"""
    try:
        if uri == "git://status":
            result = subprocess.run(["git", "status", "--porcelain"], 
                                  capture_output=True, text=True, check=True)
            return result.stdout
        
        elif uri == "git://log":
            result = subprocess.run(["git", "log", "--oneline", "-10"], 
                                  capture_output=True, text=True, check=True)
            return result.stdout
        
        elif uri == "git://branches":
            result = subprocess.run(["git", "branch", "-a"], 
                                  capture_output=True, text=True, check=True)
            branches = [branch.strip().replace("* ", "") for branch in result.stdout.split("\n") if branch.strip()]
            return json.dumps({"branches": branches}, indent=2)
            
    except subprocess.CalledProcessError as e:
        return f"Git error: {e.stderr}"
    
    raise ValueError(f"Unknown resource: {uri}")

@app.list_tools()
async def list_tools():
    return [
        Tool(
            name="git_commit",
            description="Create a git commit with specified message",
            inputSchema={
                "type": "object",
                "properties": {
                    "message": {"type": "string", "description": "Commit message"},
                    "add_all": {"type": "boolean", "default": False, "description": "Add all changes before committing"}
                },
                "required": ["message"]
            }
        ),
        Tool(
            name="git_create_branch",
            description="Create and switch to a new git branch",
            inputSchema={
                "type": "object",
                "properties": {
                    "branch_name": {"type": "string", "description": "Name of the new branch"}
                },
                "required": ["branch_name"]
            }
        )
    ]

@app.call_tool()
async def call_tool(name: str, arguments: dict):
    """Git 명령 실행"""
    try:
        if name == "git_commit":
            message = arguments["message"]
            add_all = arguments.get("add_all", False)
            
            if add_all:
                subprocess.run(["git", "add", "."], check=True)
            
            result = subprocess.run(["git", "commit", "-m", message], 
                                  capture_output=True, text=True, check=True)
            return [TextContent(type="text", text=f"Commit successful: {result.stdout}")]
        
        elif name == "git_create_branch":
            branch_name = arguments["branch_name"]
            result = subprocess.run(["git", "checkout", "-b", branch_name], 
                                  capture_output=True, text=True, check=True)
            return [TextContent(type="text", text=f"Branch created: {result.stdout}")]
            
    except subprocess.CalledProcessError as e:
        return [TextContent(type="text", text=f"Git error: {e.stderr}")]
    
    raise ValueError(f"Unknown tool: {name}")
```

### 4.3 웹 API MCP 서버

```typescript
// web_api_mcp_server/src/index.ts
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import {
  CallToolRequestSchema,
  ListToolsRequestSchema,
} from "@modelcontextprotocol/sdk/types.js";

class WebAPIMCPServer {
  private server: Server;
  private apiKey: string;

  constructor() {
    this.apiKey = process.env.API_KEY || "";
    this.server = new Server(
      {
        name: "web-api-server",
        version: "1.0.0",
      },
      {
        capabilities: {
          tools: {},
        },
      }
    );

    this.setupHandlers();
  }

  private setupHandlers() {
    this.server.setRequestHandler(ListToolsRequestSchema, async () => ({
      tools: [
        {
          name: "fetch_user_data",
          description: "Fetch user data from external API",
          inputSchema: {
            type: "object",
            properties: {
              userId: {
                type: "string",
                description: "User ID to fetch",
              },
            },
            required: ["userId"],
          },
        },
        {
          name: "send_notification",
          description: "Send notification via external service",
          inputSchema: {
            type: "object",
            properties: {
              message: {
                type: "string",
                description: "Notification message",
              },
              recipient: {
                type: "string",
                description: "Recipient identifier",
              },
            },
            required: ["message", "recipient"],
          },
        },
      ],
    }));

    this.server.setRequestHandler(CallToolRequestSchema, async (request) => {
      const { name, arguments: args } = request.params;

      if (name === "fetch_user_data") {
        try {
          const response = await fetch(`https://api.example.com/users/${args.userId}`, {
            headers: {
              'Authorization': `Bearer ${this.apiKey}`,
              'Content-Type': 'application/json',
            },
          });

          if (!response.ok) {
            throw new Error(`API request failed: ${response.status}`);
          }

          const userData = await response.json();
          return {
            content: [
              {
                type: "text",
                text: JSON.stringify(userData, null, 2),
              },
            ],
          };
        } catch (error) {
          return {
            content: [
              {
                type: "text",
                text: `Error fetching user data: ${error}`,
              },
            ],
            isError: true,
          };
        }
      }

      if (name === "send_notification") {
        try {
          const response = await fetch('https://api.notification-service.com/send', {
            method: 'POST',
            headers: {
              'Authorization': `Bearer ${this.apiKey}`,
              'Content-Type': 'application/json',
            },
            body: JSON.stringify({
              message: args.message,
              recipient: args.recipient,
            }),
          });

          if (!response.ok) {
            throw new Error(`Notification failed: ${response.status}`);
          }

          return {
            content: [
              {
                type: "text",
                text: "Notification sent successfully",
              },
            ],
          };
        } catch (error) {
          return {
            content: [
              {
                type: "text",
                text: `Error sending notification: ${error}`,
              },
            ],
            isError: true,
          };
        }
      }

      throw new Error(`Tool not found: ${name}`);
    });
  }

  async run() {
    const transport = new StdioServerTransport();
    await this.server.connect(transport);
  }
}

const server = new WebAPIMCPServer();
server.run().catch(console.error);
```

---

## 5. 베스트 프랙티스

### 5.1 보안

#### 입력 검증
```python
def validate_sql_query(query: str) -> bool:
    """SQL 인젝션 방지를 위한 기본 검증"""
    dangerous_keywords = ['DROP', 'DELETE', 'TRUNCATE', 'UPDATE', 'INSERT', 'ALTER']
    query_upper = query.upper()
    return not any(keyword in query_upper for keyword in dangerous_keywords)

@app.call_tool()
async def call_tool(name: str, arguments: dict):
    if name == "execute_query":
        query = arguments["query"]
        
        if not validate_sql_query(query):
            return [TextContent(type="text", text="Query contains potentially dangerous operations")]
            
        # 안전한 쿼리 실행
```

#### 환경변수 사용
```python
import os

# API 키나 민감한 정보는 환경변수로 관리
API_KEY = os.getenv("API_KEY")
DATABASE_URL = os.getenv("DATABASE_URL", "sqlite:///default.db")

if not API_KEY:
    raise ValueError("API_KEY environment variable is required")
```

### 5.2 에러 처리

```python
@app.call_tool()
async def call_tool(name: str, arguments: dict):
    try:
        # 도구 실행 로직
        result = perform_operation(arguments)
        return [TextContent(type="text", text=str(result))]
    
    except ValidationError as e:
        return [TextContent(type="text", text=f"Validation error: {str(e)}")]
    
    except ExternalServiceError as e:
        return [TextContent(type="text", text=f"External service error: {str(e)}")]
    
    except Exception as e:
        # 예상치 못한 에러는 로깅하고 일반적인 메시지 반환
        logger.error(f"Unexpected error in {name}: {str(e)}")
        return [TextContent(type="text", text="An unexpected error occurred")]
```

### 5.3 성능 최적화

#### 연결 풀링
```python
import asyncpg
import asyncio

class DatabaseMCPServer:
    def __init__(self):
        self.pool = None
    
    async def initialize_pool(self):
        """데이터베이스 연결 풀 초기화"""
        self.pool = await asyncpg.create_pool(
            DATABASE_URL,
            min_size=1,
            max_size=10,
            command_timeout=60
        )
    
    async def execute_query(self, query: str):
        """연결 풀을 사용한 쿼리 실행"""
        async with self.pool.acquire() as connection:
            return await connection.fetch(query)
```

#### 캐싱
```python
from functools import lru_cache
import time

class CachedMCPServer:
    def __init__(self):
        self.cache = {}
    
    def cached_resource(self, uri: str, ttl: int = 300):
        """TTL 기반 캐싱"""
        now = time.time()
        if uri in self.cache:
            cached_data, timestamp = self.cache[uri]
            if now - timestamp < ttl:
                return cached_data
        
        # 캐시 미스 - 새로 가져오기
        data = self.fetch_resource_data(uri)
        self.cache[uri] = (data, now)
        return data
```

### 5.4 로깅 및 모니터링

```python
import logging
import json
from datetime import datetime

# 로깅 설정
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('mcp_server.log'),
        logging.StreamHandler()
    ]
)

logger = logging.getLogger(__name__)

@app.call_tool()
async def call_tool(name: str, arguments: dict):
    start_time = datetime.now()
    
    logger.info(f"Tool execution started: {name}")
    logger.debug(f"Arguments: {json.dumps(arguments, indent=2)}")
    
    try:
        result = await execute_tool_logic(name, arguments)
        
        execution_time = (datetime.now() - start_time).total_seconds()
        logger.info(f"Tool execution completed: {name} ({execution_time:.2f}s)")
        
        return result
        
    except Exception as e:
        execution_time = (datetime.now() - start_time).total_seconds()
        logger.error(f"Tool execution failed: {name} ({execution_time:.2f}s) - {str(e)}")
        raise
```

---

## 6. 트러블슈팅

### 6.1 일반적인 문제들

#### 문제 1: 서버 연결 실패
```bash
Error: Failed to connect to MCP server 'my-server'
```

**해결책:**
1. 서버 실행 파일 확인
```bash
# Python 서버 직접 실행 테스트
python -m my_server.server

# Node.js 서버 직접 실행 테스트
node dist/index.js
```

2. 권한 확인
```bash
# 실행 권한 부여
chmod +x my-server-binary
```

3. 의존성 확인
```bash
# Python 의존성 설치
pip install -r requirements.txt

# Node.js 의존성 설치
npm install
```

#### 문제 2: 도구 호출 실패
```bash
Error: Tool 'my-tool' execution failed
```

**해결책:**
1. 도구 스키마 확인
```python
# inputSchema가 올바른지 확인
{
    "type": "object",
    "properties": {
        "param1": {"type": "string", "description": "Parameter 1"}
    },
    "required": ["param1"]  # 필수 파라미터 명시
}
```

2. 파라미터 검증
```python
@app.call_tool()
async def call_tool(name: str, arguments: dict):
    if name == "my-tool":
        # 필수 파라미터 확인
        if "param1" not in arguments:
            raise ValueError("Missing required parameter: param1")
```

#### 문제 3: 리소스 읽기 실패
```bash
Error: Resource 'my-resource' not found
```

**해결책:**
1. URI 매칭 확인
```python
@app.read_resource()
async def read_resource(uri: str):
    logger.debug(f"Requested URI: {uri}")  # 디버깅용 로그
    
    if uri == "resource://my-data":  # 정확한 URI 매칭
        return "data content"
    else:
        logger.warning(f"Unknown resource URI: {uri}")
        raise ValueError(f"Unknown resource: {uri}")
```

2. 리소스 목록과 일치성 확인
```python
@app.list_resources()
async def list_resources():
    return [
        Resource(
            uri="resource://my-data",  # read_resource와 같은 URI 사용
            name="My Data",
            description="Data description",
            mimeType="text/plain"
        )
    ]
```

### 6.2 디버깅 도구

#### MCP Inspector 사용
```bash
# MCP Inspector 설치
npm install -g @modelcontextprotocol/inspector

# 서버 검사
mcp-inspector python -m my_server.server
```

#### 로그 레벨 조정
```python
# 디버그 모드 활성화
import logging
logging.basicConfig(level=logging.DEBUG)

# 특정 모듈만 디버그
logger = logging.getLogger("my_mcp_server")
logger.setLevel(logging.DEBUG)
```

#### 수동 테스트
```bash
# stdio 서버 수동 테스트
echo '{"jsonrpc": "2.0", "id": 1, "method": "initialize", "params": {"protocolVersion": "2024-11-05", "capabilities": {}}}' | python -m my_server.server
```

### 6.3 성능 문제 해결

#### 메모리 사용량 모니터링
```python
import psutil
import os

def log_memory_usage():
    process = psutil.Process(os.getpid())
    memory_info = process.memory_info()
    logger.info(f"Memory usage: {memory_info.rss / 1024 / 1024:.2f} MB")

@app.call_tool()
async def call_tool(name: str, arguments: dict):
    log_memory_usage()  # 호출 전 메모리 사용량
    result = await execute_tool(name, arguments)
    log_memory_usage()  # 호출 후 메모리 사용량
    return result
```

#### 응답 시간 최적화
```python
import asyncio
from concurrent.futures import ThreadPoolExecutor

class OptimizedMCPServer:
    def __init__(self):
        self.executor = ThreadPoolExecutor(max_workers=4)
    
    @app.call_tool()
    async def call_tool(self, name: str, arguments: dict):
        if name == "cpu_intensive_task":
            # CPU 집약적 작업은 별도 스레드에서 실행
            loop = asyncio.get_event_loop()
            result = await loop.run_in_executor(
                self.executor, 
                self.cpu_intensive_function, 
                arguments
            )
            return [TextContent(type="text", text=str(result))]
```

이 가이드를 통해 개발자는 Claude Code와 통합되는 효과적인 MCP 서버를 개발하고 운영할 수 있습니다.