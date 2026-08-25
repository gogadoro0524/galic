# Airgraph MCP 설치 안내

Airgraph는 AI 에이전트가 여러 세션에 걸쳐 같은 맥락을 읽고 쓸 수 있게 하는 호스팅형 MCP 서버입니다. 로컬 서버를 실행할 필요 없이 클라우드 엔드포인트를 연결하고 브라우저에서 로그인하면 됩니다.

> MCP 엔드포인트: `https://mcp.airgraph.cloud/mcp`

[English README](README.md) · [상세 설치](INSTALL.md) · [에이전트용 지침](AGENTS.md)

## Codex

`~/.codex/config.toml`에 다음을 추가합니다.

```toml
[mcp_servers.airgraph]
url = "https://mcp.airgraph.cloud/mcp"
auth = "oauth"
```

그다음 로그인합니다.

```bash
codex mcp login airgraph
```

Codex 또는 ChatGPT 데스크톱 앱에서는 **Settings → MCP servers → Add server**에서 **Streamable HTTP**를 선택하고 위 주소를 넣어도 됩니다.

## Claude Code

```bash
claude mcp add --transport http airgraph --scope user https://mcp.airgraph.cloud/mcp
claude mcp login airgraph
```

Claude Code 안에서 `/mcp`를 실행하고 브라우저 로그인을 진행해도 됩니다.

## 다른 MCP 클라이언트

- 이름: `airgraph`
- 전송 방식: Streamable HTTP
- URL: `https://mcp.airgraph.cloud/mcp`
- 인증: OAuth 2.0

토큰을 채팅에 붙여 넣지 마세요. MCP 클라이언트가 브라우저 로그인과 토큰 보관을 담당해야 합니다.

## 연결 확인

에이전트에게 다음과 같이 말합니다.

```text
Airgraph의 connection_context를 호출해 연결된 워크스페이스를 확인하고,
list_node_types를 호출해 사용할 수 있는 타입을 알려줘.
```

노드를 만들기 전에는 항상 `list_node_types`를 먼저 호출해야 합니다. 원본 자료는 `append_record`로 추가하며, 정정이 필요하면 기존 기록을 덮어쓰지 않고 `supersedes`로 이어 붙입니다.

## 문제 해결

- 브라우저에서 MCP 주소를 직접 열었을 때 `Cannot GET /mcp`가 나오는 것은 정상입니다. MCP 클라이언트는 인증된 HTTP `POST` 요청을 사용합니다.
- `401 Unauthorized`가 나오면 OAuth 로그인을 다시 진행합니다.
- Codex: `codex mcp list` → `codex mcp login airgraph`
- Claude Code: `claude mcp list` → `claude mcp login airgraph` 또는 `/mcp`
- 예전에 수동 토큰을 넣었다면 해당 Authorization 헤더를 삭제하고 OAuth로 다시 연결합니다.
