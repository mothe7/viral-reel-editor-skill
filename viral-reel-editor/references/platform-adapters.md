# Reference: AI Platform Adapters & Capability Matrix

| Environment | Local Files | Shell / Python | MCP | Local MP4 Render | Integration Mode |
|---|---|---|---|---|---|
| Claude Code | Yes | Yes | Yes (stdio) | Yes | Full local via `mcp-server/server.py` or `vre` CLI |
| Google Antigravity | Yes | Yes | Yes (stdio) | Yes | Full local via `mcp-server/server.py` or `vre` CLI |
| Cursor | Yes | Yes | Yes (stdio) | Yes | `.cursor/rules/*.mdc` + MCP stdio |
| Codex CLI | Yes | Yes | Yes (stdio) | Yes | `AGENTS.md` + MCP stdio |
| Gemini CLI | Yes | Yes | Yes (stdio) | Yes | `GEMINI.md` + MCP stdio |
| ChatGPT Web / Custom GPT | **No** | Ephemeral sandbox only | Remote opt-in | **No** | Planning-only (`edit_plan.json` for local `vre`) |
| Gemini Web / Gems / AI Studio | **No** | **No** | No | **No** | Planning-only (`edit_plan.json` for local `vre`) |
| Generic MCP Agents | Host-dependent | Host-dependent | Yes | Shared `--allow-root` only | Use `--plan-only` if host lacks media access |

**Important:** Always run the MCP server with explicit `--allow-root <media_workspace>` directories (or `--plan-only`). Never expose stdio MCP directly to the public internet without an authenticated HTTPS gateway.
