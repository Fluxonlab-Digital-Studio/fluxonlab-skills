# Connect to FluxonLab

The server address is `https://app.fluxonlab.com/mcp`. It is a remote MCP server over HTTPS (Streamable HTTP) with OAuth
sign-in. There is nothing to install and no key to copy.

## Add the server

**Claude Code**

```bash
claude mcp add --transport http fluxonlab https://app.fluxonlab.com/mcp
```

Then open `/mcp`, choose `fluxonlab` and sign in.

**Codex**

```bash
codex mcp add fluxonlab --url https://app.fluxonlab.com/mcp
```

Then sign in with `codex mcp login fluxonlab`.

**Cursor.** Add this to `mcp.json` and follow the sign-in prompt:

```json
{ "mcpServers": { "fluxonlab": { "url": "https://app.fluxonlab.com/mcp" } } }
```

**Other apps.** Look for "custom connector", "remote MCP server" or "MCP over HTTP" in the settings and enter the address. The
app must support OAuth sign-in.

## Sign in

The app opens FluxonLab in the browser. The member signs in, reviews the permissions as a whole and approves them. The
connection lasts up to 30 days, then the app asks for a new sign-in. Members see and disconnect their connected apps on the
[connections page](https://app.fluxonlab.com/account/connections?tab=apps) of their account.

## When a tool is missing or refused

- **No `fluxon_` tools at all.** The server is not added, or the sign-in is not finished. In Claude Code, `/mcp` shows the state.
- **`insufficient_scope`.** The connection does not have the permission the tool needs. [tools.md](tools.md) lists the permission
  of each tool. Reconnect and approve it.
- **A tool of a paid plan.** It needs a Creator, Pro or Scale membership. [tools.md](tools.md) marks the tools of the Free
  plan.
- **The connection worked before and now asks for a sign-in.** It has expired or the member disconnected it. Sign in again.
