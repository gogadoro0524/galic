# Airgraph MCP

**Persistent, workspace-scoped context for AI agents over the Model Context Protocol (MCP).**

Airgraph is a hosted Streamable HTTP MCP server for persistent agent memory and shared context. Connect Codex, Claude Code, Claude Desktop, Cursor, VS Code, or another MCP client; sign in with OAuth; and let your agents read and write the same durable workspace across sessions.

> MCP endpoint: `https://mcp.airgraph.cloud/mcp`

[한국어 설치 안내](README.ko.md) · [Detailed installation](INSTALL.md) · [Agent instructions](AGENTS.md) · [Security](SECURITY.md)

## Install in two minutes

### Codex

Add this to `~/.codex/config.toml`:

```toml
[mcp_servers.airgraph]
url = "https://mcp.airgraph.cloud/mcp"
auth = "oauth"
```

Then authenticate:

```bash
codex mcp login airgraph
```

In the Codex or ChatGPT desktop app, you can instead open **Settings → MCP servers → Add server**, choose **Streamable HTTP**, and enter the endpoint above.

### Claude Code

```bash
claude mcp add --transport http airgraph --scope user https://mcp.airgraph.cloud/mcp
claude mcp login airgraph
```

You can also run `/mcp` inside Claude Code and complete the browser sign-in there.

### Other MCP clients

Add a remote/custom MCP server with these values:

| Setting | Value |
| --- | --- |
| Name | `airgraph` |
| Transport | Streamable HTTP |
| URL | `https://mcp.airgraph.cloud/mcp` |
| Authentication | OAuth 2.0 |

Your client should open a browser for login and consent. Do not create or paste a shared API key.

## Verify the connection

Ask your agent:

```text
Use Airgraph. Call connection_context to confirm the connected workspace,
then call list_node_types and tell me which types are available.
```

A successful `connection_context` call confirms the authenticated user and the one workspace bound to that connection.

## What Airgraph provides

- Typed nodes whose properties are validated against workspace-defined JSON Schemas
- Workspace-scoped search and reads
- Durable node creation shared across agent sessions
- An append-only evidence record ledger
- Corrections that preserve history by superseding an earlier record instead of overwriting it
- OAuth authentication with a stable user, connection, and workspace boundary

The current core deliberately stays small: connect, inspect context, list types, search and read nodes, create typed nodes, and append immutable records.

## First useful prompts

```text
Search Airgraph for anything related to our deployment decision.
```

```text
Before saving this, call list_node_types. Create the best matching typed node
for this decision and summarize why we made it.
```

```text
Append this source material to Airgraph's evidence ledger. If it corrects an
older record, preserve both and use supersedes.
```

## For AI agents installing Airgraph

Read [AGENTS.md](AGENTS.md). The short version:

1. Configure the hosted Streamable HTTP endpoint; do not launch a local stdio server.
2. Use the client's OAuth flow; never request that the user paste an access token into chat.
3. Verify with `connection_context`.
4. Call `list_node_types` before `create_node`.
5. Finish the user's original Airgraph task after authentication succeeds.

## Troubleshooting

- Opening the MCP URL in a normal browser may show `Cannot GET /mcp`. That is expected: MCP clients use authenticated HTTP `POST` requests.
- `401 Unauthorized` means the client still needs OAuth login or its stored session has expired.
- Codex: run `codex mcp list`, then `codex mcp login airgraph`.
- Claude Code: run `claude mcp list`, then `claude mcp login airgraph`, or use `/mcp`.
- If a previous Airgraph connection used a manually copied legacy token, remove that authorization header and reconnect with OAuth.

See [INSTALL.md](INSTALL.md) for project-scoped configuration and additional diagnostics.

## License

Documentation in this repository is available under the [MIT License](LICENSE).
