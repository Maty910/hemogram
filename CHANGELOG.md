# Changelog

## Unreleased

- ANSI color for human output (`resume`, `usage`, `tasks`, `health`): project headers, runtimes, agents and roles, costs, memory kinds, due reviews, priorities, tags, health status and warnings.
- `--color auto|always|never` and `--no-color`. `auto` colors only on a terminal and respects `NO_COLOR` and `TERM=dumb`; `--json`, `--jsonl`, MCP replies and `brief` are never colored.
- New `style.blood` module (`Style.plain()`/`Style.colored()`, `strip_ansi`); renderers take a `Style` and plain output equals colored output with escapes stripped. 24 unit tests.

## 0.1.0 — 2026-12-23

First working cut.

- `hemogram resume`: journal from the latest daily note, then per project: worktrees (OpenCode and Claude sessions merged by task slug), recent top-level sessions, Engram memories with review-due flags, OpenCode open todos, Obsidian notes and open vault tasks.
- `hemogram brief`: the same context as a Markdown pack for an agent session.
- `hemogram usage [--days N]`: cost, tokens and runs per project, agent role and model, built from OpenCode's `session_v2` row costs.
- `hemogram tasks [--project P] [--since N]`: open markdown checkboxes from the vault, dated notes first.
- `hemogram health`: source status, schema detection, SQLite size and free-page ratio from the file header, review-due memories and warnings.
- `hemogram mcp`: MCP server over stdio (newline-delimited JSON-RPC 2.0 via Blood's `jsonrpc` package) exposing `hemogram_resume`, `hemogram_usage`, `hemogram_tasks`, `hemogram_health`.
- `hemogram init`: writes an example config to `~/.config/hemogram/config.toml`.
- Config: TOML file, environment overrides, vault auto-detection, agent→role map, per-project vault rules.
- JSON output (`--json`) and NDJSON output (`--jsonl`) for `bjq` pipelines.
- 22 unit tests; read-only access to OpenCode, Engram and the vault.
