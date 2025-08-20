# Claude Code 아키텍처 분석 보고서

## 목차
1. [전체 개요](#1-전체-개요)
2. [레포지토리 구조 분석](#2-레포지토리-구조-분석)
3. [Claude Code 구현 아키텍처](#3-claude-code-구현-아키텍처)
4. [MCP (Model Context Protocol) 분석](#4-mcp-model-context-protocol-분석)
5. [커스터마이징 가능한 부분](#5-커스터마이징-가능한-부분)
6. [개발자 가이드](#6-개발자-가이드)

---

## 1. 전체 개요

### 1.1 Claude Code란?
Claude Code는 Anthropic이 개발한 AI 기반 코딩 도구로, 터미널에서 자연어 명령을 통해 코드베이스를 이해하고 작업을 수행하는 agentic 코딩 도구입니다.

### 1.2 중요 발견사항
**현재 레포지토리의 성격**: 
- 이 레포지토리는 **Claude Code의 소스 코드가 아닌 공개 문서화 및 이슈 관리용 레포지토리**입니다
- 실제 구현체는 `@anthropic-ai/claude-code` npm 패키지로 배포됩니다 (현재 v1.0.85)
- 소스 코드는 Anthropic의 비공개 레포지토리에서 관리됩니다

### 1.3 기술 스택 정보
- **배포**: npm 패키지 (Node.js 18+ 필요)
- **플랫폼**: 크로스 플랫폼 (Windows, macOS, Linux)
- **실행 파일**: `cli.js`
- **메인 모듈**: `sdk.mjs`
- **타입 정의**: `sdk.d.ts`

---

## 2. 레포지토리 구조 분석

### 2.1 현재 레포지토리 파일 구조
```
claude-code/
├── .devcontainer/           # VS Code 개발 컨테이너 설정
│   ├── devcontainer.json   # 개발환경 구성
│   ├── Dockerfile          # 컨테이너 이미지 빌드
│   └── init-firewall.sh    # 방화벽 초기화 스크립트
├── .github/                # GitHub 워크플로우
│   └── workflows/          # CI/CD 파이프라인
├── .claude/                # Claude Code 설정
│   ├── commands/           # 사용자 정의 명령어
│   └── settings.local.json # 로컬 설정
├── examples/               # 사용 예제
│   └── hooks/              # Hook 예제
├── scripts/                # 유틸리티 스크립트
├── docs/                   # 문서 (이 파일이 생성된 위치)
└── README.md               # 프로젝트 소개
```

### 2.2 핵심 구성 요소

#### 2.2.1 DevContainer 설정
- **목적**: 개발환경 표준화
- **베이스 이미지**: Node.js 20
- **포함 도구**: git, zsh, fzf, gh, iptables 등
- **Claude Code 설치**: npm을 통한 최신 버전 설치

#### 2.2.2 GitHub Actions
- **트리거**: `@claude` 멘션 시 자동 실행
- **사용 액션**: `anthropics/claude-code-action@beta`
- **권한**: 이슈 및 PR 읽기 권한

---

## 3. Claude Code 구현 아키텍처

### 3.1 배포 패키지 분석

**npm 패키지 정보 (`@anthropic-ai/claude-code`):**
- 현재 버전: 1.0.85
- 패키지 크기: 77MB+ (압축 해제 시)
- 파일 수: 53개
- 의존성: Sharp (이미지 처리용, 플랫폼별 옵션 의존성)

### 3.2 추론된 아키텍처 구조

```mermaid
graph TB
    A[사용자 터미널] --> B[Claude Code CLI]
    B --> C[SDK Core]
    C --> D[MCP Client]
    C --> E[Tool Manager]
    C --> F[AI Agent]
    
    F --> G[Anthropic API]
    D --> H[Local MCP Servers]
    D --> I[Remote MCP Servers]
    E --> J[Built-in Tools]
    
    J --> K[File Operations]
    J --> L[Git Operations]
    J --> M[Bash Commands]
    J --> N[Web Search]
    
    subgraph "MCP 생태계"
        H --> O[Custom Tools]
        I --> P[Third-party Services]
    end
```

### 3.3 핵심 컴포넌트

#### 3.3.1 CLI 인터페이스 (`cli.js`)
- 진입점 역할
- 명령어 파싱
- 사용자 입력 처리

#### 3.3.2 SDK Core (`sdk.mjs`)
- 핵심 비즈니스 로직
- AI 에이전트 관리
- 도구 실행 엔진

#### 3.3.3 Built-in Tools
분석된 도구 목록:
- **파일 시스템**: Read, Write, Edit, Glob, LS
- **Git 작업**: 자동 커밋, PR 생성
- **웹**: WebFetch, WebSearch
- **실행**: Bash, 코드 실행
- **작업 관리**: TodoWrite

---

## 4. MCP (Model Context Protocol) 분석

### 4.1 MCP 아키텍처 개요

Claude Code는 **MCP 클라이언트**로 동작하며, 다양한 MCP 서버와 연결하여 기능을 확장합니다.

### 4.2 MCP 연결 방식

#### 4.2.1 Local Stdio Servers
```bash
claude mcp add <name> <command> [args...]
```
- 로컬 프로세스로 실행
- 직접적인 시스템 접근 필요한 도구에 적합

#### 4.2.2 Remote MCP Servers
- HTTP/SSE를 통한 원격 연결
- 벤더가 관리하는 서버
- OAuth 2.0 인증 지원

#### 4.2.3 Desktop Extensions (DXT)
- 원클릭 설치 패키지
- 의존성 포함된 번들

### 4.3 MCP 구성 스코프

1. **Local**: 현재 프로젝트에만 적용
2. **Project**: `.mcp.json`을 통한 팀 공유
3. **User**: 여러 프로젝트에서 사용

### 4.4 MCP 기능

#### 4.4.1 Resource Access
- `@` 멘션을 통한 리소스 참조
- 파일과 동일한 방식으로 접근

#### 4.4.2 Slash Commands
- `/mcp__servername__promptname` 형식
- MCP 서버가 제공하는 프롬프트

---

## 5. 커스터마이징 가능한 부분

### 5.1 사용자 정의 명령어 (Commands)

**위치**: `.claude/commands/`

#### 5.1.1 명령어 구조
```markdown
---
allowed-tools: Bash(git checkout --branch:*), Bash(git add:*)
description: 명령어 설명
---

명령어 내용
```

#### 5.1.2 예제 명령어들

**1. commit-push-pr.md**
- Git 워크플로우 자동화
- 브랜치 생성, 커밋, PR 생성을 한 번에 처리

**2. dedupe.md**
- GitHub 이슈 중복 탐지
- 에이전트 기반 복잡한 작업 처리

### 5.2 Hooks 시스템

**위치**: `examples/hooks/`

#### 5.2.1 Hook 타입
- **PreToolUse**: 도구 사용 전 실행
- **PostToolUse**: 도구 사용 후 실행

#### 5.2.2 Hook 예제 (bash_command_validator_example.py)
```python
# 설정 예제
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "python3 /path/to/validator.py"
          }
        ]
      }
    ]
  }
}
```

**기능**: 
- `grep` → `rg` 자동 변환
- 명령어 검증 및 제안

### 5.3 권한 설정

**위치**: `.claude/settings.local.json`

```json
{
  "permissions": {
    "allow": [
      "Bash(npm info:*)",
      "WebFetch(domain:docs.anthropic.com)"
    ],
    "deny": [],
    "ask": []
  }
}
```

---

## 6. 개발자 가이드

### 6.1 MCP 서버 개발 가이드

#### 6.1.1 MCP 서버 연결
```bash
# Local stdio 서버 추가
claude mcp add my-server python /path/to/server.py

# 서버 목록 확인
claude mcp list

# 서버 제거
claude mcp remove my-server
```

#### 6.1.2 프로젝트 수준 구성 (.mcp.json)
```json
{
  "servers": {
    "puppeteer": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-puppeteer"]
    },
    "sentry": {
      "command": "npx", 
      "args": ["@sentry/mcp-server"]
    }
  }
}
```

### 6.2 커스텀 도구 개발

#### 6.2.1 MCP 서버 구현 패턴
1. **표준 MCP 프로토콜 준수**
2. **도구(Tools) 노출**
3. **리소스(Resources) 제공**
4. **프롬프트(Prompts) 정의**

#### 6.2.2 보안 고려사항
- OAuth 2.0 인증 사용
- 최소 권한 원칙 적용
- 입력 검증 필수

### 6.3 CI/CD 통합

#### 6.3.1 GitHub Actions 설정
```yaml
- name: Run Claude Code
  uses: anthropics/claude-code-action@beta
  with:
    anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

#### 6.3.2 DevContainer 활용
- 표준화된 개발 환경
- Claude Code 사전 설치
- 필요한 도구들 자동 구성

### 6.4 확장성 고려사항

#### 6.4.1 스케일링
- MCP 서버는 독립적으로 스케일 가능
- Remote MCP 서버 사용 권장 (프로덕션)

#### 6.4.2 유지보수성
- 명령어와 Hook을 통한 모듈화
- 버전 관리 (.mcp.json을 git으로 관리)
- 문서화 필수

---

## 7. 결론

Claude Code는 강력한 확장성을 제공하는 AI 코딩 도구입니다:

1. **MCP를 통한 무한 확장성**: 표준화된 프로토콜로 모든 도구 연결 가능
2. **사용자 정의 가능**: Commands, Hooks, 권한 설정을 통한 맞춤화
3. **팀 협업 지원**: 프로젝트 수준 설정 공유
4. **엔터프라이즈 준비**: 보안, 인증, 스케일링 고려

개발자는 이 분석을 바탕으로 Claude Code를 효과적으로 활용하고 필요에 따라 확장할 수 있습니다.