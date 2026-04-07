# Synapse MCP Boilerplate

**synapse-cli**를 AI 코딩 도구와 함께 사용하기 위한 MCP(Model Context Protocol) 설정 템플릿입니다.

이 저장소의 설정 파일을 프로젝트에 복사하면, **Claude Code**나 **ChatGPT Codex** 같은 AI 도구가 자연어로 Synapse 플랫폼의 ML 워크플로우를 관리할 수 있습니다.

---

## 목차

- [synapse-cli란?](#synapse-cli란)
- [사전 준비](#사전-준비)
- [설치 방법](#설치-방법)
- [초기 설정 (로그인)](#초기-설정-로그인)
- [AI 도구별 MCP 설정](#ai-도구별-mcp-설정)
  - [Claude Code](#claude-code)
  - [ChatGPT Codex](#chatgpt-codex)
  - [Claude Desktop](#claude-desktop)
  - [Cursor / Windsurf](#cursor--windsurf)
- [사용 예시](#사용-예시)
- [MCP로 사용 가능한 기능](#mcp로-사용-가능한-기능)
- [문제 해결](#문제-해결)

---

## synapse-cli란?

[synapse-cli](https://github.com/datamaker-kr/synapse-cli)는 **Synapse** (데이터 중심 ML 워크플로우 관리 플랫폼)의 CLI 도구입니다. 터미널에서 프로젝트, 실험, 데이터셋, 모델, 작업 등을 관리할 수 있으며, **MCP 서버 모드**를 통해 AI 도구와 연동할 수 있습니다.

---

## 사전 준비

- **Go 1.25 이상** 설치 필요 ([공식 설치 가이드](https://go.dev/doc/install))
- Synapse 플랫폼 계정 (이메일/비밀번호)

---

## 설치 방법

### 방법 1: `go install` (권장)

```bash
go install github.com/datamaker-kr/synapse-cli/cmd/synapse@latest
```

> `$GOPATH/bin`이 PATH에 포함되어 있어야 합니다. 포함되지 않은 경우:
> ```bash
> # ~/.zshrc 또는 ~/.bashrc에 추가
> export PATH="$PATH:$(go env GOPATH)/bin"
> ```

### 방법 2: 릴리스 바이너리 다운로드

[GitHub Releases](https://github.com/datamaker-kr/synapse-cli/releases) 페이지에서 OS에 맞는 바이너리를 다운로드합니다.

```bash
# macOS (Apple Silicon) 예시
curl -LO https://github.com/datamaker-kr/synapse-cli/releases/latest/download/synapse_darwin_arm64
chmod +x synapse_darwin_arm64
sudo mv synapse_darwin_arm64 /usr/local/bin/synapse
```

### 설치 확인

```bash
synapse --version
```

---

## 초기 설정 (로그인)

synapse-cli를 처음 사용할 때 로그인이 필요합니다:

```bash
synapse login
```

이메일과 비밀번호를 입력하면 인증 토큰이 로컬에 저장됩니다.

```bash
# 워크스페이스 목록 확인
synapse tenant list

# 워크스페이스 선택
synapse tenant select

# 연결 상태 확인
synapse health
```

---

## AI 도구별 MCP 설정

### Claude Code

**프로젝트 단위 설정** (권장): 프로젝트 루트에 `.mcp.json` 파일을 배치합니다.

```bash
# 이 저장소의 .mcp.json을 프로젝트에 복사
cp .mcp.json /path/to/your/project/.mcp.json
```

또는 직접 생성:

```json
{
  "mcpServers": {
    "synapse": {
      "command": "synapse",
      "args": ["mcp"]
    }
  }
}
```

Claude Code를 실행하면 자동으로 MCP 서버를 인식합니다.

**전역 설정**: 모든 프로젝트에서 사용하려면 `~/.claude/settings.json`에 추가합니다:

```json
{
  "mcpServers": {
    "synapse": {
      "command": "synapse",
      "args": ["mcp"]
    }
  }
}
```

### ChatGPT Codex

ChatGPT Codex(CLI)에서 MCP 서버를 사용하려면, 프로젝트 루트에 `.mcp.json` 파일을 배치합니다. 형식은 동일합니다:

```json
{
  "mcpServers": {
    "synapse": {
      "command": "synapse",
      "args": ["mcp"]
    }
  }
}
```

> Codex CLI는 프로젝트 루트의 `.mcp.json`을 자동으로 감지합니다.

### Claude Desktop

`claude_desktop_config.json` 파일에 추가합니다:

- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "synapse": {
      "command": "synapse",
      "args": ["mcp"]
    }
  }
}
```

### Cursor / Windsurf

각 에디터의 MCP 설정에 동일한 서버 구성을 추가합니다. 자세한 내용은 각 에디터의 MCP 문서를 참조하세요.

---

## 사용 예시

MCP 설정 후 AI 도구에서 자연어로 Synapse를 조작할 수 있습니다:

| 요청 (자연어) | 실행되는 작업 |
|---|---|
| "현재 프로젝트 목록을 보여줘" | 프로젝트 리스트 조회 |
| "실험 결과를 확인해줘" | 실험 목록/상세 조회 |
| "새 데이터셋을 만들어줘" | 데이터셋 생성 |
| "모델 학습 작업 상태를 확인해줘" | 작업(Job) 상태 조회 |
| "워크스페이스를 전환해줘" | 테넌트 선택 |

### 구체적인 대화 예시

```
사용자: 현재 워크스페이스의 프로젝트 목록을 보여줘
AI: [synapse MCP를 통해 프로젝트 목록 조회]
    현재 3개의 프로젝트가 있습니다:
    1. image-classification (활성)
    2. nlp-experiment (활성)
    3. data-pipeline-v2 (보관됨)

사용자: image-classification 프로젝트의 최근 실험을 확인해줘
AI: [synapse MCP를 통해 실험 목록 조회]
    최근 실험 결과입니다:
    - exp-001: accuracy 0.95, loss 0.12 (완료)
    - exp-002: accuracy 0.97, loss 0.08 (완료)
```

---

## MCP로 사용 가능한 기능

synapse-cli MCP 서버는 총 **21개의 도구**를 제공합니다:

### 조회 (13개)
프로젝트, 실험, 데이터셋, 모델, 작업(Job), 태스크 등 주요 리소스의 목록 조회 및 상세 조회

### 생성/수정 (4개)
리소스 생성, 업데이트 등 쓰기 작업 (안전 장치 포함)

### 설정 관리 (4개)
인증, 워크스페이스 전환, 서버 설정 등

---

## 문제 해결

### `synapse: command not found`

PATH에 Go 바이너리 경로가 포함되지 않았을 수 있습니다:

```bash
export PATH="$PATH:$(go env GOPATH)/bin"
```

셸 설정 파일(`~/.zshrc` 또는 `~/.bashrc`)에 위 줄을 추가하고 터미널을 재시작하세요.

### MCP 서버가 인식되지 않음

1. `synapse mcp` 명령이 정상 동작하는지 확인:
   ```bash
   synapse mcp
   ```
2. `.mcp.json` 파일이 프로젝트 **루트** 디렉토리에 있는지 확인
3. AI 도구를 재시작

### 인증 오류

```bash
# 기존 인증 정보 삭제 후 재로그인
synapse logout
synapse login
```

### 워크스페이스 접근 오류

```bash
# 현재 선택된 워크스페이스 확인
synapse tenant list

# 다른 워크스페이스로 전환
synapse tenant select
```

---

## 참고 링크

- [synapse-cli GitHub](https://github.com/datamaker-kr/synapse-cli)
- [Go 설치 가이드](https://go.dev/doc/install)
- [MCP (Model Context Protocol) 소개](https://modelcontextprotocol.io)
- [Claude Code 문서](https://docs.anthropic.com/en/docs/claude-code)

---

## 라이선스

이 보일러플레이트는 자유롭게 사용할 수 있습니다. synapse-cli의 라이선스는 [원본 저장소](https://github.com/datamaker-kr/synapse-cli)를 참조하세요.
