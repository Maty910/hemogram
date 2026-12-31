# Hemogram — agent notes

Hemogram is a Blood package (0.0.28, early pre-alpha) that reads OpenCode, Engram and an Obsidian
vault read-only and exposes the result as a CLI and an MCP stdio server.

## Commands

```sh
blood test                 # inner loop (unit tests live beside the code)
blood check                # finish gate: types, ownership, effects
blood lint                 # finish gate: style; dependency advisories may appear
blood build -o hemogram    # release binary
# interactive check: hemogram tui  (needs a real TTY; tests cover it headlessly via tui.TestApp)
```

Read Blood's own `skills/blood/SKILL.md` before changing `.blood` files. Blood has no `use`,
no `let mut`, no inherent `impl`, no `.to_str()` on str slices (use `.clone()`), and closures with
two parameters need explicit types: `{ (a: T, b: T) -> Ordering => ... }`.

## Invariants

- **Read-only sources.** Never write to `opencode.db`, `engram.db`, the vault or any git repository
  (radar uses `pkg/git` readers only). Only `bsqlite.Database.open`. The only allowed writes are
  Hemogram's own claims file (`<state_dir>/claims.json`) through `claims.save` and its vault note
  cache (`<state_dir>/vault_index.json`) through `vault_cache.save` (both atomic).
- **Never select credential tables** (`account`, `credential`, `env_secret`) or engine internals.
- **Missing source is data, not a crash.** Adapters return `ok: false` + `error`, and other sources
  keep rendering.
- **The JSON-RPC handler is pure.** `jsonrpc.Handler::call` cannot declare `needs`; host work
  happens in `mcp.precompute` before the handler frames the reply.
- **Public repo content is English.** Source strings, README, CHANGELOG, code comments.

## Map

`opencode.blood` / `engram.blood` / `vault.blood` adapters → `config.blood` (defaults, TOML, rules)
→ `core.blood` (view builders) and `focus.blood` (ranked context for `hemogram focus`) → `model.blood`
(`@derive(std.Json)` views) → `render.blood` (text, takes a `style.Style`) and `mcp.blood`
(JSON-RPC/stdio). `engram.blood` also has a read-only trigram FTS5 search over `observations_fts`
(quoted terms, substring fallback) used by focus; Engram stays read-only. `style.blood` holds the ANSI palette and
`resolve` (`--color`, TTY, `NO_COLOR`, `TERM=dumb`); JSON, JSONL, MCP and `brief` are always
plain. `radar.blood` is the read-only worktree radar (`hemogram worktrees`): it merges OpenCode
and Engram worktree candidates and reads branch + dirty status with Blood's pure `pkg/git`
library (no git binary, no index writes). `claims.blood` stores short-lived leases in
`<state_dir>/claims.json` (issue-key matching, conflict/force, atomic save); `radar.blood` shows
claims and `mcp.blood` exposes `hemogram_claims`, `hemogram_claim` and `hemogram_release`.
`tui_screen.blood` is `hemogram tui` on `pkg/tui`, with `terminal` and `ui.tokens` as direct
deps (declared in `package.blood`): project sidebar + detail, radar view and focus view, redrawn from the same
documents; its keys/drawing are tested headlessly with `tui.TestApp`. `main.blood` parses flags and
dispatches. `focus --brief` is the plain-Markdown session-start context pack; MCP exposes
`hemogram_focus` alongside the resume/tasks/worktrees/claims/health tools. `progress.blood` is the
stderr-only CLI loading spinner (silent when stderr is not a TTY, under `TERM=dumb` or with
`HEMOGRAM_NO_SPINNER=1`).

## Known limits

- OpenCode schema support is `session_v2` (tested on 2.6.7). Unknown schemas surface in `health`.
- Engram timestamps are UTC text; comparisons are lexicographic on `YYYY-MM-DD HH:MM:SS`.
- Usage "last active" uses OpenCode's `time_updated`; automation sessions are hidden from the
  multi-project resume unless a project is requested.
- The vault note cache (`vault_index.json`) keys staleness on `(mtime_ms, size)`, not a content
  hash: a note rewritten with the same modified time and byte size is reused stale (accepted
  trade-off). Each cache entry stores only a note's relative path, mtime+size, title, date, daily
  flag, and its open task text/tags — never the full note body — and never transcripts
  (`*.transcript.md` are listed as metadata outside the vault, never cached or read).
