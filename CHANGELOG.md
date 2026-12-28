# Changelog

## 0.2.0 — 2026-12-27

- **Worktree radar**: `hemogram worktrees [--project P] [--json | --jsonl]` and the MCP tool `hemogram_worktrees`. Merges worktrees seen in OpenCode and Engram sessions and reads branch, staged/unstaged/untracked paths and conflicts with Blood's pure `pkg/git` library (no git binary, no index writes). Flags `overlap` (shared dirty paths), `same_task` (same issue key), `stale` dirty worktrees (older than `stale_days`, default 14) and `active` ones (within `active_minutes`, default 120).
- **Red and violet palette**: terminal colors now use bright red (Blood) and violet accents with the existing bold/dim structure. Human output stays optional: `--color auto|always|never`, `--no-color`, `NO_COLOR`, `TERM=dumb`; `brief`, `--json`, `--jsonl` and MCP replies are always plain.
- **README overhaul**: hero banner, architecture diagram, CLI/radar/MCP reference, configuration and roadmap.
- New dependencies: Blood's `git` package (with `diff` and `walk` grants). 29 unit tests.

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
