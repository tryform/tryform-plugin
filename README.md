# TryForm plugin for coding agents

Connects your coding agent to [TryForm](https://tryform.io):

- **`tryform`** — the TryForm MCP server (`https://mcp.tryform.io/mcp`): create
  and update forms, read and delete submissions, manage webhooks and ephemeral
  forms. Needs a TryForm workspace API key.
- **`tryform-docs`** — the TryForm docs MCP server
  (`https://docs.tryform.io/mcp`): search and read the documentation. No key
  needed.

## Get an API key

Create one in the TryForm dashboard on your workspace's **API Keys** page and export it
in the shell your agent starts from. Never commit it.

```bash
export TRYFORM_API_KEY="tf_live_..."
```

## Claude Code

```bash
claude plugin marketplace add tryform/tryform-plugin
claude plugin install tryform@tryform
```

Inside Claude Code the same works as `/plugin marketplace add tryform/tryform-plugin`
then `/plugin install tryform@tryform`. The plugin's `.mcp.json` reads
`${TRYFORM_API_KEY}` from your environment.

Without the plugin:

```bash
claude mcp add --transport http tryform https://mcp.tryform.io/mcp --header "Authorization: Bearer $TRYFORM_API_KEY"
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

> **Unverified:** `agy plugin validate` accepts this shape (`serverUrl` is
> required), but it does not check unknown keys, so whether Antigravity sends
> `headers`, and whether it expands `${VAR}` placeholders, could not be
> confirmed locally. Paste the literal key until that is confirmed. This repo
> deliberately ships no Antigravity `mcp_config.json`, and keeps MCP and
> variable fields out of `.antigravity-plugin/plugin.json`, for the same reason.
>
> `.antigravity-plugin/plugin.json` validates against
> `https://antigravity.google/schemas/v1/plugin.json`. The locally installed
> `agy` 1.1.22 only reads a root-level `plugin.json` and has no `--strict`
> flag; a copy of the manifest placed at the root passes `agy plugin validate`.

## Cursor

`~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project):

```json
{
  "mcpServers": {
    "tryform": {
      "url": "https://mcp.tryform.io/mcp",
      "headers": { "Authorization": "Bearer ${env:TRYFORM_API_KEY}" }
    },
    "tryform-docs": {
      "url": "https://docs.tryform.io/mcp"
    }
  }
}
```

## Files

| Path                              | Purpose                                        |
| --------------------------------- | ---------------------------------------------- |
| `.claude-plugin/plugin.json`      | Claude Code plugin manifest                    |
| `.claude-plugin/marketplace.json` | Lets this repo act as its own marketplace      |
| `.mcp.json`                       | The two MCP servers the plugin adds            |
| `.antigravity-plugin/plugin.json` | Antigravity manifest: name, logo, prompts      |
| `assets/logo.svg`                 | Square TryForm logo                            |

## License

MIT — see [LICENSE](LICENSE).
