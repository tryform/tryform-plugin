# TryForm plugin for coding agents

Connects your coding agent to [TryForm](https://tryform.io):

- **`tryform`** — the TryForm MCP server (`https://mcp.tryform.io/mcp`): create
  and update forms, read and delete submissions, manage webhooks and ephemeral
  forms. Signs in with OAuth 2.1, or takes a TryForm workspace API key.
- **`tryform-docs`** — the TryForm docs MCP server
  (`https://docs.tryform.io/mcp`): search and read the documentation. Public,
  no sign-in or key.

## Authentication

- **OAuth 2.1 (default).** `.mcp.json` lists the server by URL with no
  `Authorization` header, so OAuth-capable clients discover sign-in from the
  server's `401` and RFC 9728 metadata. You pick a workspace and scopes on the
  TryForm consent screen, and can revoke the app later under **Settings →
  Connected apps**.
- **API key (`tf_live_...`).** For CI, headless and CLI agents that can't open
  a browser. Create one on your workspace's **API keys** page and send it as
  `Authorization: Bearer tf_live_...`. Never commit it.

`.mcp.json` deliberately ships no `Authorization` header: a header with an
unset or unexpanded `${TRYFORM_API_KEY}` reaches the server as an invalid key
(`401 invalid_api_key`) instead of a clean "sign in" challenge, which stops
some clients from falling back to OAuth.

## Claude Code

```bash
claude plugin marketplace add tryform/tryform-plugin
claude plugin install tryform@tryform
```

Inside Claude Code the same works as `/plugin marketplace add tryform/tryform-plugin`
then `/plugin install tryform@tryform`. Run `/mcp`, select `tryform` and choose
**Authenticate** to sign in.

Without the plugin, or with an API key for headless use:

```bash
# OAuth
claude mcp add --transport http tryform https://mcp.tryform.io/mcp
# API key (CI / headless)
claude mcp add --transport http tryform https://mcp.tryform.io/mcp --header "Authorization: Bearer $TRYFORM_API_KEY"
# Docs (public)
claude mcp add --transport http tryform-docs https://docs.tryform.io/mcp
```

## Antigravity (App, IDE and CLI)

`.antigravity-plugin/plugin.json` gives Antigravity the plugin's name, logo and
suggested prompts. It holds no MCP servers or variables: those go in your own
`mcp_config.json`, as below.

Antigravity reads MCP servers from `mcp_config.json` (in the app/IDE: **Agent
panel → … → MCP Servers → Manage MCP Servers → View raw config**). Remote
servers use `serverUrl`:

### Antigravity CLI (`1.1.22`) notes

- `agy plugin install` on `1.1.22` falls back to reading `.claude-plugin/` and converts HTTP entries in `.mcp.json` into empty `stdio` entries (and ignores `.antigravity-plugin/plugin.json`). Configure both servers manually in `~/.gemini/config/mcp_config.json` using `serverUrl`:
  - `tryform-docs`: `{ "serverUrl": "https://docs.tryform.io/mcp" }`
  - `tryform`: `{ "serverUrl": "https://mcp.tryform.io/mcp", "headers": { "Authorization": "Bearer tf_live_YOUR_KEY" } }`
- `agy 1.1.22` does **not** interpolate `${TRYFORM_API_KEY}` inside `headers.Authorization` (it sends the literal string and receives `401 Unauthorized`). Until OAuth 2.1 is live, use a scoped key directly in local config and avoid committing that file.

```json
{
  "mcpServers": {
    "tryform": {
      "serverUrl": "https://mcp.tryform.io/mcp",
      "headers": { "Authorization": "Bearer <your TryForm API key>" }
    },
    "tryform-docs": {
      "serverUrl": "https://docs.tryform.io/mcp"
    }
  }
}
```

Paste the literal key: `${TRYFORM_API_KEY}`-style placeholders are not
expanded (see below). Whether Antigravity can sign in with OAuth instead has
not been verified; if it can, drop `headers` from the `tryform` entry.

### Known `agy` 1.1.22 caveats (verified)

- **`agy plugin install` ignores `.antigravity-plugin/plugin.json`.** It falls
  back to `.claude-plugin/` and this repo's `.mcp.json`, and it turns the two
  HTTP servers into **empty `stdio` entries** that cannot connect. Add the
  servers to `mcp_config.json` by hand as shown above instead of relying on the
  installed plugin's MCP entries.
- **`${TRYFORM_API_KEY}` is not interpolated in `headers.Authorization`.** The
  placeholder is sent literally and the server answers `401 invalid_api_key`.
  Use the literal `Bearer tf_live_...` value in your own (uncommitted)
  `mcp_config.json`.
- `agy` 1.1.22 only reads a root-level `plugin.json` and has no `--strict`
  flag; a copy of `.antigravity-plugin/plugin.json` placed at the root passes
  `agy plugin validate`. The manifest itself validates against
  `https://antigravity.google/schemas/v1/plugin.json`.

This repo therefore ships no Antigravity `mcp_config.json`, and keeps MCP and
variable fields out of `.antigravity-plugin/plugin.json`.

## Cursor

`~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project):

```json
{
  "mcpServers": {
    "tryform": {
      "url": "https://mcp.tryform.io/mcp"
    },
    "tryform-docs": {
      "url": "https://docs.tryform.io/mcp"
    }
  }
}
```

Cursor starts the OAuth sign-in for `tryform`. For an API key instead, add
`"headers": { "Authorization": "Bearer ${env:TRYFORM_API_KEY}" }` to the
`tryform` entry.

## Files

| Path                              | Purpose                                        |
| --------------------------------- | ---------------------------------------------- |
| `.claude-plugin/plugin.json`      | Claude Code plugin manifest                    |
| `.claude-plugin/marketplace.json` | Lets this repo act as its own marketplace      |
| `.mcp.json`                       | The two MCP servers the plugin adds (no auth header, so OAuth) |
| `.antigravity-plugin/plugin.json` | Antigravity manifest: name, logo, prompts      |
| `assets/logo.svg`                 | Square TryForm logo (SVG)                      |
| `assets/logo.png`, `assets/logo-192.png` | Square 512 and 192 px PNGs for directory and marketplace submissions |

## License

MIT — see [LICENSE](LICENSE).
