# Changelog

## 0.6.0 — 2026-12-31

- **Setup wizard**: `hemogram init` runs a line-prompt wizard (OpenCode database, Engram database, Obsidian vault, state directory, an optional initial project rule, then a preview and confirmation) when both stdin and stdout are a terminal; `--yes` forces the existing non-interactive behavior, and `--opencode-db`/`--engram-db`/`--vault`/`--state-dir` work with or without it. An existing config is only overwritten after confirming, and is backed up first. On confirmation it also checks whether OpenCode already registers `hemogram` as an MCP server and prints the registration snippet otherwise. New `wizard.blood` (pure step machine) and `Config.to_toml`.
- **Radar speed + progress bar**: candidates whose path no longer exists, or idle longer than `radar_prune_days` (default 90, env `HEMOGRAM_RADAR_PRUNE_DAYS`), are pruned before the git scan; `--all` (CLI `worktrees`/`focus`) or `all: true` (MCP `hemogram_worktrees`/`hemogram_focus`) scans every candidate. The interactive `hemogram tui` always scans every candidate, including on a `r` refresh, so it never starts silently dropping a worktree it already showed. Surviving candidates are scanned concurrently everywhere (`std.tasks.run_workers`), including the CLI `worktrees`/`focus` commands, which show a live Blood-red/violet done/total progress bar driven by worker completions instead of a fixed per-candidate step (it terminates on worker completion even if a tick is lost); output is unchanged byte-for-byte modulo the new pruned-count note. A candidate path a stat call cannot check (e.g. a permission error) is kept and reported with a `git_error`, instead of being pruned as missing.
- **Vault scoping & meetings**: project folder rules now match at a path-segment boundary (`apps/**` no longer matches `other-apps-archive/x.md`) — **a behavior change** from the previous substring match. Hex voice transcripts (`*.transcript.md`) are invisible by default and surfaced as `meetings` (title + date only, body never read) nested in `resume` and `focus` when a project opts in with `include_transcripts = true` under its `[projects.x]` folder rule.
- **Vault cache**: a new `vault_index.json` cache in `state_dir` (pure optimization, identical output on or off) skips re-parsing unchanged notes, keyed on modified time and byte size; disable with `vault_cache = false` or `HEMOGRAM_NO_VAULT_CACHE`.
- **Integration**: `Config.to_toml` (and the wizard preview that wraps it) now round-trips `radar_prune_days`, `vault_cache` and per-project `include_transcripts` alongside the existing scalar fields and `folders`/`keywords`; the non-interactive `hemogram init` config template and the README document all three. 109 unit tests (up from 45 in 0.5.1).

## 0.5.1 — 2026-12-30

- **Toolchain**: moved to Blood **0.0.28** (`blood update` / `blood toolchain use`) and refreshed `package.lock` with `blood pkg update` (packages now pin `refs/tags/v0.0.28`).
- Compatibility with 0.0.28: `Grant` now requires an explicit `source` field; `bsqlite` gained a `.Random` capability requirement; `blood check` now rejects symbols reached only transitively (`terminal.*` and `ui.tokens.*` used in `tui_screen.blood` needed their own `Dep` entries instead of a `Grant` via `tui`); `tui.Color` was replaced by `ui.tokens.PackedColor` (migrated with `blood rewrite --to 0.0.28 --from 0.0.25 --apply`). No behavior change; 45 tests pass.
- Added `.github/pull_request_template.md` (Summary / Changes / Validation / Notes) so PRs state clearly what was done.

## 0.5.0 — 2026-12-28

- **Context and focus**: `hemogram focus [QUERY] [--project P] [--limit N] [--brief] [--json | --jsonl]` builds one focused context pack from Engram and Hemogram: active claims and worktrees first, then relevant Engram memories, OpenCode open todos, Obsidian notes/tasks and recent sessions. Items are ranked, trimmed to `--limit` (default 5) and the remainder is reported as `+N hidden`.
- **Engram full-text search**: read-only search over `observations_fts` (trigram FTS5 tokenizer) with quoted/escaped terms, bm25 + recency order, project filter, and a substring fallback for terms shorter than three characters or stores without the FTS table. Snippets are centered on the first matching term. Still never writes to `engram.db`.
- **Session-start brief**: `hemogram focus --brief` prints a compact plain-Markdown context pack (no ANSI) for a session-start hook or for pasting into an agent.
- **MCP**: new `hemogram_focus` tool (`query?`, `project?`, `limit?`) returning the focused text doc; nine tools total.
- **TUI focus view**: third view (`3` / `f`, `Tab` cycles projects → radar → focus) showing the selected project's claims, worktrees, memories, todos, tasks, sessions and notes with hidden counts; `j`/`k` switches the project.
- **CLI loading spinner**: every human CLI command (`resume`, `brief`, `focus`, `usage`, `tasks`, `worktrees`, `claims`, `claim`, `release`, `health`) shows the same red/violet braille spinner on stderr while reading sources, then clears it before output. `focus` and `worktrees` switch to a live done/total progress bar while the worktree scan runs concurrently, redrawn from worker completions (a pulsing Blood-red marker, a violet-bracketed fill bar and elapsed time) rather than a fixed per-candidate step. It is only active when stderr is a TTY (pipes, `--json`/`--jsonl`, MCP and `TERM=dumb` stay clean; `HEMOGRAM_NO_SPINNER=1` disables it).
- New `focus.blood` module and `FocusDoc` JSON views; `engram.blood` gains read-only FTS search; focus renderers added for terminal and Markdown; new `progress.blood` spinner. 45 unit tests.

## 0.4.1 — 2026-12-28

- **Toolchain**: moved to Blood **0.0.25** (`blood update`) and refreshed `package.lock` with `blood pkg update` (packages now pin `refs/tags/v0.0.25`).
- Compatibility with the stricter 0.0.25 ownership checks: own decoded MCP tool arguments before borrowing them (`mcp.blood`) and bind the selected project before cloning its name in the TUI draw path (`tui_screen.blood`). No behavior change; 38 tests pass.

## 0.4.0 — 2026-12-28

- **Terminal UI**: `hemogram tui`, built on Blood's `pkg/tui` (retained-frame, whole-cell layout; the `tui` package plus its `terminal` dependency are declared with their grants in `package.blood`). It requires an interactive terminal and exits with code 2 with a hint otherwise.
  - **projects** view: project sidebar (worktrees, open todos, due reviews) and a detail pane with worktrees (including `claimed @agent` badges), recent sessions, Engram memories, OpenCode todos, notes and vault tasks.
  - **radar** view: active claims, collision findings (`overlap`, `same_task`) and every worktree with branch, runtime, claimed/dirty/stale state and changed files.
  - Keys: `j`/`k` or arrows move the project selection, `PgDn`/`PgUp` (or `d`/`u`) scroll, `Home`/`g` and `End` jump, `Tab` (or `1`/`2`) switches views, `r` reloads every source and the radar, `q`/`Esc`/`Ctrl-C` quits.
  - Palette matches the CLI (Blood red + violet) via `pkg/tui` colors; the architecture diagram now shows the TUI as a shipped surface.
  - **Animated loading splash** on start: a braille spinner while reading OpenCode, Engram and Obsidian, then live `scanning worktrees n/total` progress as each candidate is inspected (radar exposes `candidates`, `scan_candidate` and `finish` so the loop can tick the spinner), cleared before the alternate screen opens.
  - **Roomier layout**: bordered sidebar and detail/radar panels with padding, a header bar with underlined active tab, blank-line separation between sections, two-line worktree and finding rows, wrapped footer key hints, and a highlighted selected project.
- Headless tests with `tui.TestApp`: drawing both views, selection/view/scroll/refresh/quit keys, sidebar badges and spinner glyphs (38 tests total).

## 0.3.0 — 2026-12-27

- **Worktree claims**: short-lived leases in Hemogram's own state file (`~/.local/state/hemogram/claims.json`, configurable with `state_dir` / `HEMOGRAM_STATE_DIR`). A claim reserves a `(project, task)` pair — or a shared issue key such as `dev-342` — for one agent until it expires.
  - CLI: `hemogram claim <task> --project P [--agent A] [--note TEXT] [--ttl-minutes N] [--force]`, `hemogram release <task> --project P [--agent A]`, `hemogram claims [--project P] [--json]`.
  - Rules: lease length `claim_ttl_minutes` (default 240), expired claims are ignored and pruned on write, the same agent renews its claim, a live claim held by another agent refuses with exit code 1 unless `--force` replaces it, and `release` without `--agent` releases any holder.
  - Radar integration: `hemogram worktrees` lists active claims and marks matching worktrees `claimed @agent until …`.
  - MCP: `hemogram_claims`, `hemogram_claim`, `hemogram_release` (eight tools total). These two write tools touch only the claims file; OpenCode, Engram, the vault and git stay read-only.
- New `claims.blood` module, `state_dir` and `claim_ttl_minutes` settings, README "Claims" section. 34 unit tests.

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
