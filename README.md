# tooldb-cowork-plugin

A Claude Code / Cowork plugin that ships the [tooldb](https://github.com/utsavbansal93/tooldb) personal tool-discovery and experience-cache system as a single installable bundle — skill + MCP server together.

## Why this exists

The `tool-search` skill prescribes MCP tools (`find_tool`, `record_experience`, `suggest_recipe`, …) that are defined by the tooldb server. Shipping the skill without the server leads to dead-end sessions where the skill triggers but its tools aren't registered. This plugin co-packages them so that anywhere the skill is installed, the MCP backend is too.

## What's inside

- `skills/tool-search/SKILL.md` — the skill's decision tree, self-setup runbook, and last-resort fallback. Kept in sync with the canonical copy in the tooldb repo.
- `.mcp.json` — registers the `tooldb` stdio MCP server via `uvx --from git+https://github.com/utsavbansal93/tooldb tooldb-mcp`. No local checkout of the tooldb repo required.
- `.claude-plugin/plugin.json` — plugin metadata.

## Requirements

- [`uv`](https://docs.astral.sh/uv/) on `PATH` (provides `uvx`).
- Python 3.11+.
- Optional: `GITHUB_TOKEN` and `BRAVE_API_KEY` in your shell environment for higher-rate discovery. Without them, the cascade still works at lower limits.

## Install

### Via the Cowork marketplace

Once this plugin is listed, install it the same way you install any other Cowork plugin. Cowork handles the MCP registration automatically from `.mcp.json`.

### Manual (Claude Code)

Register the MCP server at user scope, then trigger the skill:

```bash
claude mcp add tooldb \
  --scope user \
  -e TOOLDB_DB_PATH=$HOME/.tooldb/tooldb.sqlite \
  -- uvx --from git+https://github.com/utsavbansal93/tooldb tooldb-mcp
```

Reload the session. The skill's decision tree lives in `skills/tool-search/SKILL.md` and is loaded automatically when you drop the file into your Claude Code skills directory.

## Data location

tooldb stores its SQLite experience cache at `~/.tooldb/tooldb.sqlite` by default. Override via `TOOLDB_DB_PATH` if you want a different location.

## Issues

Bug reports, feature requests, and "Track 3 fallback" auto-filed issues go to <https://github.com/utsavbansal93/tooldb/issues>.

## License

TBD. The parent [tooldb](https://github.com/utsavbansal93/tooldb) repo is unlicensed at the time of writing; this plugin inherits that status until a LICENSE file is added.
