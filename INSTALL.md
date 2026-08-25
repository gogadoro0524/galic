# Install Airgraph MCP

Airgraph is a hosted Streamable HTTP MCP server. There is no package to install and no local server process to keep running.

## Connection details

| Setting | Value |
| --- | --- |
| Server name | `airgraph` |
| Endpoint | `https://mcp.airgraph.cloud/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.0 Authorization Code + PKCE |

## Codex

### User-wide setup

Edit `~/.codex/config.toml`:

```toml
[mcp_servers.airgraph]
url = "https://mcp.airgraph.cloud/mcp"
auth = "oauth"
```

Then run:

```bash
codex mcp login airgraph
codex mcp list
```

### Project-scoped setup

For a trusted project, create or update `.codex/config.toml` in the project root with the same table. Codex loads project-scoped MCP configuration only after the project is trusted.

### Desktop app setup

1. Open **Settings → MCP servers**.
2. Select **Add server**.
3. Enter `airgraph` as the name.
4. Choose **Streamable HTTP**.
5. Enter `https://mcp.airgraph.cloud/mcp`.
6. Save, restart when prompted, and select **Authenticate**.

## Claude Code

### User-wide setup

```bash
claude mcp add --transport http airgraph --scope user https://mcp.airgraph.cloud/mcp
claude mcp login airgraph
claude mcp list
```

### Project-scoped setup

Run this from the project root:

```bash
claude mcp add --transport http airgraph --scope project https://mcp.airgraph.cloud/mcp
```

This writes `.mcp.json`. Claude Code asks for approval before using a project-scoped server from that file. Open an interactive Claude Code session, approve it, then use `/mcp` to authenticate.

Equivalent `.mcp.json`:

```json
{
  "mcpServers": {
    "airgraph": {
      "type": "http",
      "url": "https://mcp.airgraph.cloud/mcp"
    }
  }
}
```

## Cursor, VS Code, Claude Desktop, and other clients

Use the client's remote or custom MCP server screen. Choose Streamable HTTP, enter the Airgraph endpoint, save, and complete the browser OAuth flow.

Client labels vary. Do not choose `stdio`, `local command`, or `SSE` when Streamable HTTP is available.

## Verification

After authentication, ask the client to call Airgraph's `connection_context` tool. Then call `list_node_types` before the first `create_node` request.

Expected core tools:

| Tool | Purpose |
| --- | --- |
| `connection_context` | Confirm the authenticated user and bound workspace |
| `list_node_types` | Inspect valid node types and property schemas |
| `search_nodes` | Search active nodes by title |
| `get_node` | Read one active node by UUID |
| `create_node` | Create a schema-validated typed node |
| `append_record` | Add immutable source material or a superseding correction |

## Diagnostics

### Browser shows `Cannot GET /mcp`

This is expected. The endpoint is not a web page; MCP clients send HTTP `POST` requests.

### The client receives `401 Unauthorized`

Complete OAuth login. If login was completed before but no longer works, clear the client's saved Airgraph authentication and run the login flow again.

### OAuth opens but the original task stops

After approving access, return to the client and retry the original request. A good agent onboarding loop should verify `connection_context` and resume the task automatically.

### A legacy token is configured

Remove manually configured Airgraph `Authorization` headers and reconnect with OAuth. Do not paste tokens into chat, source control, or issue reports.

## Canonical references

- [OpenAI: Model Context Protocol in Codex](https://developers.openai.com/codex/mcp)
- [Anthropic: Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp)
- [Model Context Protocol](https://modelcontextprotocol.io/)
