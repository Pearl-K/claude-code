# Claude Code UML 설계도 및 상세 아키텍처

## 목차
1. [전체 시스템 아키텍처](#1-전체-시스템-아키텍처)
2. [컴포넌트 다이어그램](#2-컴포넌트-다이어그램)
3. [MCP 프로토콜 시퀀스](#3-mcp-프로토콜-시퀀스)
4. [Tool 실행 플로우](#4-tool-실행-플로우)
5. [클래스 구조 추론](#5-클래스-구조-추론)

---

## 1. 전체 시스템 아키텍처

### 1.1 고수준 아키텍처 다이어그램

```mermaid
graph TB
    subgraph "사용자 환경"
        USER[사용자]
        TERMINAL[터미널]
        IDE[VS Code/IDE]
        BROWSER[웹 브라우저]
    end

    subgraph "Claude Code 코어"
        CLI[CLI Interface<br/>cli.js]
        SDK[SDK Core<br/>sdk.mjs]
        AGENT[AI Agent Manager]
        TOOL_MGR[Tool Manager]
        MCP_CLIENT[MCP Client]
    end

    subgraph "AI 서비스"
        ANTHROPIC[Anthropic API<br/>Claude Models]
    end

    subgraph "도구 생태계"
        BUILTIN[Built-in Tools]
        LOCAL_MCP[Local MCP Servers]
        REMOTE_MCP[Remote MCP Servers]
        GITHUB_ACTION[GitHub Actions]
    end

    subgraph "외부 서비스"
        GITHUB[GitHub API]
        WEB[Web Services]
        DATABASES[(Databases)]
        MONITORING[Monitoring Tools]
    end

    %% 연결관계
    USER --> TERMINAL
    USER --> IDE
    USER --> BROWSER
    
    TERMINAL --> CLI
    IDE --> CLI
    BROWSER --> GITHUB_ACTION
    
    CLI --> SDK
    SDK --> AGENT
    SDK --> TOOL_MGR
    SDK --> MCP_CLIENT
    
    AGENT --> ANTHROPIC
    TOOL_MGR --> BUILTIN
    MCP_CLIENT --> LOCAL_MCP
    MCP_CLIENT --> REMOTE_MCP
    
    GITHUB_ACTION --> SDK
    
    BUILTIN --> GITHUB
    BUILTIN --> WEB
    LOCAL_MCP --> DATABASES
    REMOTE_MCP --> MONITORING
    
    %% 스타일링
    classDef user fill:#e1f5fe
    classDef core fill:#f3e5f5
    classDef ai fill:#fff3e0
    classDef tools fill:#e8f5e8
    classDef external fill:#fce4ec
    
    class USER,TERMINAL,IDE,BROWSER user
    class CLI,SDK,AGENT,TOOL_MGR,MCP_CLIENT core
    class ANTHROPIC ai
    class BUILTIN,LOCAL_MCP,REMOTE_MCP,GITHUB_ACTION tools
    class GITHUB,WEB,DATABASES,MONITORING external
```

### 1.2 배포 아키텍처

```mermaid
graph LR
    subgraph "개발 환경"
        DEV[개발자 머신]
        DEVCONTAINER[DevContainer]
    end

    subgraph "배포 파이프라인"
        NPM_REG[npm Registry]
        GITHUB_REG[GitHub Actions]
    end

    subgraph "실행 환경"
        PROD_LOCAL[로컬 실행]
        PROD_CI[CI/CD 환경]
        PROD_CLOUD[클라우드 환경]
    end

    DEV --> DEVCONTAINER
    DEVCONTAINER --> NPM_REG
    NPM_REG --> PROD_LOCAL
    NPM_REG --> PROD_CI
    GITHUB_REG --> PROD_CI
    PROD_CI --> PROD_CLOUD
```

---

## 2. 컴포넌트 다이어그램

### 2.1 핵심 컴포넌트 구조

```mermaid
graph TB
    subgraph "CLI Layer"
        CLI_PARSER[Command Parser]
        CLI_CONFIG[Configuration Manager]
        CLI_AUTH[Authentication Manager]
    end

    subgraph "SDK Core Layer"
        SESSION_MGR[Session Manager]
        CONTEXT_MGR[Context Manager]
        MEMORY_MGR[Memory Manager]
        SECURITY_MGR[Security Manager]
    end

    subgraph "AI Agent Layer"
        AGENT_CORE[Agent Core]
        CONVERSATION[Conversation Manager]
        PLANNING[Task Planning]
        EXECUTION[Execution Engine]
    end

    subgraph "Tool Layer"
        TOOL_REGISTRY[Tool Registry]
        TOOL_EXECUTOR[Tool Executor]
        TOOL_VALIDATOR[Tool Validator]
        PERMISSION[Permission Manager]
    end

    subgraph "MCP Layer"
        MCP_CLIENT[MCP Client]
        SERVER_MGR[Server Manager]
        PROTOCOL[Protocol Handler]
        TRANSPORT[Transport Layer]
    end

    subgraph "Built-in Tools"
        FILE_OPS[File Operations]
        GIT_OPS[Git Operations]
        BASH_EXEC[Bash Executor]
        WEB_CLIENT[Web Client]
        SEARCH_ENGINE[Search Engine]
    end

    %% 연결관계
    CLI_PARSER --> SESSION_MGR
    CLI_CONFIG --> CONTEXT_MGR
    CLI_AUTH --> SECURITY_MGR
    
    SESSION_MGR --> AGENT_CORE
    CONTEXT_MGR --> CONVERSATION
    MEMORY_MGR --> PLANNING
    SECURITY_MGR --> PERMISSION
    
    AGENT_CORE --> EXECUTION
    CONVERSATION --> PLANNING
    PLANNING --> EXECUTION
    
    EXECUTION --> TOOL_EXECUTOR
    TOOL_EXECUTOR --> TOOL_REGISTRY
    TOOL_VALIDATOR --> PERMISSION
    
    TOOL_REGISTRY --> MCP_CLIENT
    TOOL_REGISTRY --> FILE_OPS
    TOOL_REGISTRY --> GIT_OPS
    TOOL_REGISTRY --> BASH_EXEC
    TOOL_REGISTRY --> WEB_CLIENT
    TOOL_REGISTRY --> SEARCH_ENGINE
    
    MCP_CLIENT --> SERVER_MGR
    SERVER_MGR --> PROTOCOL
    PROTOCOL --> TRANSPORT
```

### 2.2 MCP 서버 연결 아키텍처

```mermaid
graph TB
    subgraph "Claude Code (MCP Client)"
        MCP_CLIENT[MCP Client]
        CONFIG[Configuration]
        AUTH[Authentication]
    end

    subgraph "Local MCP Servers"
        LOCAL_STDIO[Stdio Server]
        LOCAL_PROCESS[Process Manager]
    end

    subgraph "Remote MCP Servers"
        REMOTE_HTTP[HTTP Server]
        REMOTE_SSE[SSE Server]
        OAUTH[OAuth Provider]
    end

    subgraph "Desktop Extensions"
        DXT_BUNDLE[Extension Bundle]
        DXT_INSTALLER[Installer]
    end

    subgraph "External Services"
        DB[(Database)]
        API[REST APIs]
        MONITORING[Monitoring]
    end

    %% 연결관계
    CONFIG --> MCP_CLIENT
    AUTH --> MCP_CLIENT
    
    MCP_CLIENT -.->|stdio| LOCAL_STDIO
    MCP_CLIENT -.->|http| REMOTE_HTTP
    MCP_CLIENT -.->|sse| REMOTE_SSE
    MCP_CLIENT -.->|install| DXT_BUNDLE
    
    LOCAL_STDIO --> LOCAL_PROCESS
    REMOTE_HTTP --> OAUTH
    REMOTE_SSE --> OAUTH
    DXT_BUNDLE --> DXT_INSTALLER
    
    LOCAL_PROCESS --> DB
    REMOTE_HTTP --> API
    REMOTE_SSE --> MONITORING
    
    %% 프로토콜 표시
    MCP_CLIENT -.->|MCP Protocol| LOCAL_STDIO
    MCP_CLIENT -.->|MCP over HTTP| REMOTE_HTTP
    MCP_CLIENT -.->|MCP over SSE| REMOTE_SSE
```

---

## 3. MCP 프로토콜 시퀀스

### 3.1 MCP 서버 초기화 시퀀스

```mermaid
sequenceDiagram
    participant User
    participant Claude as Claude Code
    participant Config as Configuration
    participant MCP as MCP Client
    participant Server as MCP Server

    User->>Claude: claude mcp add server-name command args
    Claude->>Config: Save server configuration
    Claude->>MCP: Initialize connection
    MCP->>Server: Send initialize request
    Server->>MCP: Return capabilities
    MCP->>Claude: Server ready
    Claude->>User: Server added successfully
    
    Note over Claude, Server: Server is now available for use
    
    User->>Claude: Use @ mention for resources
    Claude->>MCP: List resources
    MCP->>Server: Get resources
    Server->>MCP: Return resources list
    MCP->>Claude: Available resources
    Claude->>User: Show autocomplete with resources
```

### 3.2 도구 실행 시퀀스

```mermaid
sequenceDiagram
    participant User
    participant Claude as Claude Code
    participant Agent as AI Agent
    participant Tools as Tool Manager
    participant MCP as MCP Server

    User->>Claude: Natural language request
    Claude->>Agent: Process request
    Agent->>Claude: Determine required tools
    Claude->>Tools: Validate permissions
    
    alt Permission granted
        Tools->>MCP: Execute tool
        MCP->>Tools: Return result
        Tools->>Agent: Tool result
        Agent->>Claude: Generate response
        Claude->>User: Show result
    else Permission denied
        Tools->>Claude: Permission error
        Claude->>User: Request permission
    end
```

---

## 4. Tool 실행 플로우

### 4.1 Tool 실행 생명주기

```mermaid
flowchart TD
    START([사용자 요청]) --> PARSE[요청 파싱]
    PARSE --> PLAN[작업 계획 수립]
    PLAN --> SELECT[도구 선택]
    SELECT --> VALIDATE[권한 검증]
    
    VALIDATE --> ALLOW{권한 허용?}
    ALLOW -->|Yes| HOOK_PRE[Pre-Hook 실행]
    ALLOW -->|No| DENY[접근 거부]
    
    HOOK_PRE --> BLOCK_CHECK{Hook에서 차단?}
    BLOCK_CHECK -->|Yes| BLOCK[실행 차단]
    BLOCK_CHECK -->|No| EXECUTE[도구 실행]
    
    EXECUTE --> HOOK_POST[Post-Hook 실행]
    HOOK_POST --> RESULT[결과 반환]
    
    DENY --> ERROR[에러 응답]
    BLOCK --> ERROR
    RESULT --> END([완료])
    ERROR --> END
    
    %% 스타일링
    classDef process fill:#e3f2fd
    classDef decision fill:#fff3e0
    classDef error fill:#ffebee
    classDef success fill:#e8f5e8
    
    class PARSE,PLAN,SELECT,HOOK_PRE,EXECUTE,HOOK_POST process
    class ALLOW,BLOCK_CHECK decision
    class DENY,BLOCK,ERROR error
    class RESULT,END success
```

### 4.2 Hook 시스템 플로우

```mermaid
flowchart LR
    subgraph "Pre-Hook Flow"
        PRE_START[도구 실행 요청]
        PRE_MATCH{Hook 매치?}
        PRE_EXEC[Hook 실행]
        PRE_CHECK{결과 확인}
        PRE_PASS[실행 허용]
        PRE_BLOCK[실행 차단]
    end
    
    subgraph "Tool Execution"
        TOOL_EXEC[실제 도구 실행]
    end
    
    subgraph "Post-Hook Flow"
        POST_START[실행 완료]
        POST_MATCH{Hook 매치?}
        POST_EXEC[Hook 실행]
        POST_RESULT[최종 결과]
    end
    
    PRE_START --> PRE_MATCH
    PRE_MATCH -->|Yes| PRE_EXEC
    PRE_MATCH -->|No| PRE_PASS
    PRE_EXEC --> PRE_CHECK
    PRE_CHECK -->|Exit 0| PRE_PASS
    PRE_CHECK -->|Exit 2| PRE_BLOCK
    
    PRE_PASS --> TOOL_EXEC
    TOOL_EXEC --> POST_START
    
    POST_START --> POST_MATCH
    POST_MATCH -->|Yes| POST_EXEC
    POST_MATCH -->|No| POST_RESULT
    POST_EXEC --> POST_RESULT
```

---

## 5. 클래스 구조 추론

### 5.1 핵심 클래스 다이어그램

```mermaid
classDiagram
    class ClaudeCode {
        -config: Configuration
        -session: SessionManager
        -agent: AIAgent
        -toolManager: ToolManager
        +run(command: string): Promise~Result~
        +initialize(): Promise~void~
        +shutdown(): void
    }

    class AIAgent {
        -anthropicClient: AnthropicClient
        -conversationHistory: Message[]
        -contextManager: ContextManager
        +processRequest(input: string): Promise~Response~
        +planTasks(request: string): Task[]
        +executeTask(task: Task): Promise~TaskResult~
    }

    class ToolManager {
        -tools: Map~string, Tool~
        -mcpClient: MCPClient
        -permissionManager: PermissionManager
        +registerTool(tool: Tool): void
        +executeTool(name: string, params: any): Promise~ToolResult~
        +validatePermission(tool: string): boolean
    }

    class MCPClient {
        -servers: Map~string, MCPServer~
        -transport: TransportLayer
        +addServer(config: ServerConfig): void
        +listResources(serverId: string): Promise~Resource[]~
        +callTool(serverId: string, tool: string, params: any): Promise~any~
    }

    class Tool {
        <<abstract>>
        +name: string
        +description: string
        +parameters: ToolParameters
        +execute(params: any): Promise~ToolResult~
        +validate(params: any): boolean
    }

    class FileOperationsTool {
        +execute(params: FileParams): Promise~ToolResult~
        -readFile(path: string): Promise~string~
        -writeFile(path: string, content: string): Promise~void~
        -editFile(path: string, changes: Change[]): Promise~void~
    }

    class GitOperationsTool {
        +execute(params: GitParams): Promise~ToolResult~
        -commitChanges(message: string): Promise~void~
        -createPR(title: string, body: string): Promise~string~
    }

    class BashTool {
        +execute(params: BashParams): Promise~ToolResult~
        -runCommand(command: string): Promise~CommandResult~
        -validateCommand(command: string): boolean
    }

    class Hook {
        <<abstract>>
        +type: HookType
        +matcher: string
        +execute(context: HookContext): Promise~HookResult~
    }

    class PreToolUseHook {
        +execute(context: PreHookContext): Promise~HookResult~
    }

    class PostToolUseHook {
        +execute(context: PostHookContext): Promise~HookResult~
    }

    %% 관계설정
    ClaudeCode --> AIAgent
    ClaudeCode --> ToolManager
    ToolManager --> MCPClient
    ToolManager --> Tool
    Tool <|-- FileOperationsTool
    Tool <|-- GitOperationsTool
    Tool <|-- BashTool
    Hook <|-- PreToolUseHook
    Hook <|-- PostToolUseHook
    ToolManager --> Hook
```

### 5.2 MCP 프로토콜 클래스 구조

```mermaid
classDiagram
    class MCPProtocol {
        <<interface>>
        +version: string
        +initialize(capabilities: Capabilities): Promise~InitResult~
        +listResources(): Promise~Resource[]~
        +listTools(): Promise~Tool[]~
        +callTool(name: string, arguments: any): Promise~any~
    }

    class StdioTransport {
        -process: ChildProcess
        +send(message: MCPMessage): Promise~void~
        +receive(): Promise~MCPMessage~
        +connect(): Promise~void~
        +disconnect(): void
    }

    class HTTPTransport {
        -baseUrl: string
        -authToken: string
        +send(message: MCPMessage): Promise~MCPResponse~
        +connect(): Promise~void~
        +authenticate(): Promise~string~
    }

    class SSETransport {
        -eventSource: EventSource
        -endpoint: string
        +send(message: MCPMessage): Promise~void~
        +onMessage(callback: Function): void
        +connect(): Promise~void~
    }

    class MCPServer {
        -id: string
        -config: ServerConfig
        -transport: Transport
        -capabilities: Capabilities
        +initialize(): Promise~void~
        +getTools(): Promise~Tool[]~
        +getResources(): Promise~Resource[]~
        +callTool(tool: string, params: any): Promise~any~
    }

    class Resource {
        +uri: string
        +name: string
        +description: string
        +mimeType: string
        +getText(): Promise~string~
        +getBlob(): Promise~Blob~
    }

    class ServerConfig {
        +name: string
        +command: string
        +args: string[]
        +env: Record~string, string~
        +timeout: number
    }

    %% 관계설정
    MCPServer --> MCPProtocol
    MCPServer --> StdioTransport
    MCPServer --> HTTPTransport
    MCPServer --> SSETransport
    MCPServer --> Resource
    MCPServer --> ServerConfig
```

### 5.3 설정 및 권한 클래스 구조

```mermaid
classDiagram
    class Configuration {
        -globalConfig: GlobalConfig
        -projectConfig: ProjectConfig
        -localConfig: LocalConfig
        +load(): void
        +save(): void
        +get(key: string): any
        +set(key: string, value: any): void
    }

    class PermissionManager {
        -permissions: Permissions
        -hooks: Hook[]
        +checkPermission(tool: string, params: any): boolean
        +addHook(hook: Hook): void
        +executePreHooks(context: HookContext): Promise~boolean~
        +executePostHooks(context: HookContext): Promise~void~
    }

    class Permissions {
        +allow: PermissionRule[]
        +deny: PermissionRule[]
        +ask: PermissionRule[]
        +match(tool: string, params: any): PermissionResult
    }

    class PermissionRule {
        +pattern: string
        +tools: string[]
        +parameters: any
        +matches(tool: string, params: any): boolean
    }

    class Command {
        +name: string
        +description: string
        +allowedTools: string[]
        +content: string
        +execute(context: CommandContext): Promise~void~
    }

    class Settings {
        +apiKeys: Record~string, string~
        +defaultModel: string
        +timeout: number
        +maxTokens: number
        +temperature: number
    }

    %% 관계설정
    Configuration --> Settings
    PermissionManager --> Permissions
    Permissions --> PermissionRule
    Configuration --> Command
```

---

## 6. 데이터 플로우 다이어그램

### 6.1 전체 데이터 플로우

```mermaid
flowchart TD
    subgraph "입력 계층"
        USER_INPUT[사용자 입력]
        CLI_ARGS[CLI 인자]
        ENV_VARS[환경변수]
        CONFIG_FILES[설정 파일]
    end

    subgraph "처리 계층"
        PARSER[입력 파서]
        CONTEXT[컨텍스트 빌더]
        PLANNER[작업 계획자]
        EXECUTOR[실행 엔진]
    end

    subgraph "AI 계층"
        ANTHROPIC_API[Anthropic API]
        CONVERSATION[대화 관리]
        MEMORY[메모리 관리]
    end

    subgraph "도구 계층"
        TOOL_REGISTRY[도구 레지스트리]
        MCP_SERVERS[MCP 서버들]
        BUILTIN_TOOLS[내장 도구들]
    end

    subgraph "출력 계층"
        TERMINAL_OUT[터미널 출력]
        FILE_CHANGES[파일 변경]
        API_CALLS[API 호출]
        WEB_REQUESTS[웹 요청]
    end

    %% 데이터 플로우
    USER_INPUT --> PARSER
    CLI_ARGS --> PARSER
    ENV_VARS --> CONTEXT
    CONFIG_FILES --> CONTEXT
    
    PARSER --> PLANNER
    CONTEXT --> PLANNER
    PLANNER --> EXECUTOR
    
    EXECUTOR --> CONVERSATION
    CONVERSATION --> ANTHROPIC_API
    ANTHROPIC_API --> MEMORY
    MEMORY --> CONVERSATION
    
    EXECUTOR --> TOOL_REGISTRY
    TOOL_REGISTRY --> MCP_SERVERS
    TOOL_REGISTRY --> BUILTIN_TOOLS
    
    MCP_SERVERS --> API_CALLS
    BUILTIN_TOOLS --> FILE_CHANGES
    BUILTIN_TOOLS --> WEB_REQUESTS
    EXECUTOR --> TERMINAL_OUT
```

### 6.2 MCP 메시지 플로우

```mermaid
sequenceDiagram
    participant CC as Claude Code
    participant MCP as MCP Client
    participant Transport as Transport
    participant Server as MCP Server

    Note over CC, Server: 서버 초기화
    CC->>MCP: initializeServer(config)
    MCP->>Transport: connect()
    Transport->>Server: initialize message
    Server->>Transport: capabilities response
    Transport->>MCP: server capabilities
    MCP->>CC: server ready

    Note over CC, Server: 리소스 조회
    CC->>MCP: getResources(serverId)
    MCP->>Transport: list_resources message
    Transport->>Server: resources request
    Server->>Transport: resources list
    Transport->>MCP: resources data
    MCP->>CC: available resources

    Note over CC, Server: 도구 실행
    CC->>MCP: callTool(serverId, toolName, params)
    MCP->>Transport: call_tool message
    Transport->>Server: tool execution request
    Server->>Transport: tool result
    Transport->>MCP: execution result
    MCP->>CC: tool output
```

이 UML 설계도는 Claude Code의 전체 아키텍처를 시각화하여 개발자가 시스템을 이해하고 확장할 수 있도록 도와줍니다.