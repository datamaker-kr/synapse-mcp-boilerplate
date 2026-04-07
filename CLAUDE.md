# Synapse MCP Boilerplate

이 저장소는 [synapse-cli](https://github.com/datamaker-kr/synapse-cli)를 AI 코딩 도구(Claude Code, ChatGPT Codex 등)와 함께 사용하기 위한 MCP 설정 템플릿입니다.

## 프로젝트에 적용하기

`.mcp.json` 파일을 프로젝트 루트에 복사하면 Claude Code에서 자동으로 synapse MCP 서버를 인식합니다.

## synapse-cli 명령어 참고

- `synapse login` — 인증 (이메일/비밀번호)
- `synapse tenant list` / `synapse tenant select` — 워크스페이스 전환
- `synapse mcp` — MCP 서버 모드 실행
- `synapse api <METHOD> <PATH>` — 직접 API 호출
