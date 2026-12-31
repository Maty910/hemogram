<p align="center">
  <img src="assets/banner.svg" alt="Hemogram: read-only context for OpenCode, Engram and Obsidian, written in Blood" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img alt="license: MIT" src="https://img.shields.io/badge/license-MIT-e11d48?style=flat-square"></a>
  <img alt="written in Blood" src="https://img.shields.io/badge/written%20in-Blood%200.0.28-a78bfa?style=flat-square">
  <img alt="MCP stdio" src="https://img.shields.io/badge/MCP-stdio%20JSON--RPC-e11d48?style=flat-square">
  <img alt="version" src="https://img.shields.io/badge/version-0.6.0-8b5cf6?style=flat-square">
</p>

<h1 align="center">Hemogram</h1>

<p align="center"><strong>A read-only lens over your OpenCode sessions, Engram memories and Obsidian vault — written in <a href="https://blood-lang.org">Blood</a>.</strong></p>

---

## Why Hemogram

Your work is already recorded in three places, but nothing connects them:

- **OpenCode** knows what ran: sessions, worktrees, agents, models, todos, cost.
- **Engram** knows what survived: decisions, discoveries, patterns, review dates.
- **Obsidian** knows what you wrote: daily notes, journal checkboxes, meeting notes.

Hemogram joins the three **by project and by worktree**, and adds a fourth lens over your disk: a **worktree radar** that reads each worktree's branch and dirty files with Blood's pure git library, plus **short-lived claims** so two parallel tasks do not silently step on each other.

It is one native binary with no runtime, no daemon and no network. It opens every source **read-only** — it never writes to `opencode.db`, `engram.db`, your vault, or any git index. The only file it writes is its own claims state (`~/.local/state/hemogram/claims.json`). Use it from the shell, from your agent over MCP, or interactively with the built-in terminal UI (`hemogram tui`).

```console
$ hemogram resume --project apps --limit 2
sources: opencode ok engram ok vault ok

journal 2026-12-23 · Daily Notes/2026-12-23.md · 2 open
  - [ ] Book the dentist #health
  - [ ] Finish the quarterly report

== apps  /home/dev/workspace/apps
  worktrees
    task-142-pagination-fix  opencode  4 sessions  last 2h  odin (plan)  Pagination audit  $1.20
    task-157-copy-review  claude  3 memory sessions  last 1d
    main  opencode  12 sessions  last 3d  odin (plan)  Weekly triage  $0.42
  recent sessions
    2026-12-23 13:12  odin (plan)  gpt-5.5  task-142-pagination-fix  Pagination audit  $0.42
  memory (Engram) · 1 review due
    2026-12-23 10:04  decision  Keep cursor pagination for reports  [api/pagination]
  open todos (OpenCode) · 3 total
    - Add a regression test  [high]  (Pagination audit)
  notes (Obsidian)
    apps/meeting-notes/2026-12-23 Weekly meeting.notes.md  (2 open)
  open tasks (Obsidian)
    - [ ] Confirm the staging deploy  — apps/sprint.md
```

---

## Contents

- [Install](#install)
- [Setup](#setup)
- [How it works](#how-it-works)
- [CLI](#cli)
- [Focus](#focus)
- [Worktree radar](#worktree-radar)
- [Claims](#claims)
- [Terminal UI](#terminal-ui)
- [MCP server](#mcp-server)
- [Configuration](#configuration)
- [Terminal colors](#terminal-colors)
- [Health](#health)
- [Project layout](#project-layout)
- [Status and roadmap](#status-and-roadmap)

---

## Install

Hemogram is built with [Blood](https://github.com/anomalyco/blood) **0.0.28** (early pre-alpha — `package.lock` pins the exact packages). You need Blood on `PATH` and Clang 16+ to link.

```sh
# 1. Blood toolchain (see the Blood README for other platforms)
curl -fsSLO https://github.com/anomalyco/blood/raw/HEAD/tools/install/install.sh && sh install.sh
export PATH="$HOME/.blood/bin:$PATH"

# 2. Build and install
git clone https://github.com/Maty910/hemogram && cd hemogram
blood test
blood build -o ~/.local/bin/hemogram
hemogram health

# 3. Optional config: an interactive wizard on a terminal, an example template otherwise
hemogram init
```

> **Requirements at a glance:** a local OpenCode 2.x database (`session_v2`, tested on 2.6.7); Engram 3.x and an Obsidian vault are optional — missing sources are reported, never fatal.

---

## Setup

`hemogram init` writes `~/.config/hemogram/config.toml`. On a terminal (both stdin and stdout a
TTY) it runs a short interactive wizard: one prompt per field (OpenCode database, Engram
database, Obsidian vault, state directory, an optional initial project rule), each validated
before you move on — press enter to accept the default, or type `abort` to cancel without writing
anything. It shows the exact TOML it is about to write and asks for confirmation; if a config
already exists it asks to back it up (`config.toml.bak-<suffix>`) before replacing it.

Anywhere else — a script, a pipe, CI — it never prompts: it writes the commented example template
(or a config built from the flags below) and never overwrites an existing file.

```sh
hemogram init                                                     # interactive on a terminal, example template otherwise
hemogram init --yes                                               # always non-interactive, even on a terminal
hemogram init --yes --opencode-db PATH --engram-db PATH --vault PATH --state-dir PATH
```

`--opencode-db`, `--engram-db`, `--vault` and `--state-dir` work with or without `--yes`: on a
terminal they prefill the wizard's defaults, non-interactively they are baked straight into the
written config. If OpenCode doesn't already register `hemogram` as an MCP server (see
[MCP server](#mcp-server)), finishing the interactive wizard prints the snippet to add.

---

## How it works

<p align="center">
  <img src="assets/architecture.svg" alt="Architecture: read-only adapters over OpenCode, Engram, Obsidian and git worktrees feed core.blood, which powers the CLI, brief, MCP server and the TUI" width="100%">
</p>

| Source | Default path | What Hemogram reads | What it never touches |
| --- | --- | --- | --- |
| **OpenCode** | `~/.local/share/opencode/opencode.db` | `session_v2`, `project`, `todo` | credentials, messages, parts, prompts |
| **Engram** | `~/.engram/engram.db` | `observations` (without auto `session_summary` rows), worktree rows of `sessions` | settings, sync state, prompts |
| **Obsidian** | auto-detected under `~/Documents`, or configured | `*.md` notes: open checkboxes, daily notes, paths and titles; `*.transcript.md` names and dates only, when a project opts in | hidden folders (`.obsidian`, `.trash`), attachments, the body of any `*.transcript.md` |
| **Git worktrees** | paths recorded by the two databases | branch, staged/unstaged/untracked paths via `pkg/git` | index, refs, any file in the repository |

Each adapter is small and independent. When both OpenCode and Engram touched a worktree, it is shown once as `mixed`. Worktrees are grouped under their real repository and appear as their own task:

- `<repo>/.claude/worktrees/<slug>` → task `<slug>`
- `~/.local/share/opencode/worktree/<hash>/<slug>` → task `<slug>`, repository from the OpenCode project row
- the main checkout → task `main`

---

## CLI

```console
hemogram resume    [--project P] [--limit N] [--json | --jsonl]   # journal + worktrees, sessions, memories, todos, notes, tasks
hemogram brief     [--project P] [--limit N] [--json]             # the same as Markdown to paste into an agent session
hemogram focus     [QUERY] [--project P] [--limit N] [--brief]    # focused context: claims, worktrees, ranked memories, todos
hemogram usage     [--days N] [--json | --jsonl]                  # cost, tokens and runs per project, agent role and model
hemogram tasks     [--project P] [--since N] [--json | --jsonl]   # open checkboxes from the vault
hemogram worktrees [--project P] [--all] [--json | --jsonl]       # radar: branch, dirty files, collisions, claims, stale
hemogram claims    [--project P] [--json]                         # active claims (leases) from Hemogram's state file
hemogram claim     <task> --project P [--agent A] [--note TEXT] [--ttl-minutes N] [--force]
hemogram release   <task> --project P [--agent A]                 # release matching active claims
hemogram tui                                                      # interactive terminal UI (project detail + radar + focus)
hemogram health    [--json]                                       # source status, database sizes, free pages, warnings
hemogram mcp                                                      # MCP server over stdio (JSON-RPC 2.0, one message per line)
hemogram init [--yes] [--opencode-db P] [--engram-db P] [--vault P] [--state-dir P]
                                                                   # interactive wizard on a terminal, config template otherwise
```

| Flag | Meaning |
| --- | --- |
| `--project P` | Lowercase project key or any substring (`apps`, `finance`, `ledger`). Without it, `resume` shows the 8 most recently active projects; `--json` lists all. |
| `--limit N` | Sessions, memories, todos, notes and tasks per project (default 3; `focus` default 5; max 20). For `worktrees`, worktree lines per project (default 12). |
| `--days N` | `usage` window in days (default 30; `0` = all time). |
| `--since N` | `tasks` only from notes dated within the last `N` days; undated tasks are left out in that mode. |
| `--json` / `--jsonl` | Whole document, or one JSON object per line. Never colored. |
| `--color auto\|always\|never`, `--no-color` | ANSI color for `resume`, `focus`, `usage`, `tasks`, `health`, `worktrees`, `claims` (default: `auto`). |
| `--brief` | `focus`: print the pack as plain Markdown for pasting or a session-start hook. |
| `--agent A`, `--note TEXT`, `--ttl-minutes N`, `--force` | `claim` / `release`: who holds the lease, a short note, lease length (default from config: 240) and takeover of another agent's live claim. |

Human CLI commands (`resume`, `brief`, `focus`, `usage`, `tasks`, `worktrees`, `claims`, `claim`, `release`, `health`) show an inline braille loading spinner on **stderr** while reading sources, then clear it before printing output. `focus` and `worktrees` scan candidate worktrees concurrently and switch the spinner to a live done/total progress bar — a pulsing Blood-red marker, a violet-bracketed fill bar and elapsed time — driven by worker completions as they actually finish, not a fixed per-candidate step. It only activates when stderr is a TTY, so pipes, redirected output, `--json`/`--jsonl` pipelines and `hemogram mcp` stay clean; set `HEMOGRAM_NO_SPINNER=1` (or `TERM=dumb`) to disable it.

**Pipe `--json` into `bjq`** (from the [Blood tool suite](https://blood-lang.org); `jq` works too):

```sh
hemogram tasks --since 7 --jsonl | bjq -r '"\(.date)  \(.text)"'
hemogram resume --json           | bjq '.projects[] | {project, worktrees: (.worktrees | length)}'
hemogram worktrees --json        | bjq '.findings[] | "\(.kind): \(.a) -> \(.b) — \(.detail)"'
```

<details>
<summary>Install <code>bjq</code> (optional)</summary>

```sh
curl --proto '=https' --tlsv1.2 -fsSL https://blood-lang.org/install-bjq.sh -o /tmp/install-bjq.sh
sh /tmp/install-bjq.sh
```

</details>

---

## Focus

`hemogram focus` answers "what matters right now?" for a project, a free-text query, or both. It keeps the actionable slice and folds the rest behind `+N hidden` counts:

- active claims and worktrees (branch, dirty state, claim badge, stale flag);
- Engram memories: with a query, full-text search over the trigram FTS5 index (`observations_fts`, with a substring fallback for short terms or older stores), ranked with snippets; without a query, project memories with review-due first;
- OpenCode open todos, Obsidian notes and open vault tasks matching the project rules, and recent non-automation sessions.

```console
$ hemogram focus auth token --project apps --limit 2
Hemogram focus · 2026-12-28 13:15 · project apps · query auth token
sources: opencode ok · engram ok · vault ok

claims
  apps  dev-342-fix  @thor  until 2026-12-28 17:00 (3h 45m left)  auth middleware
worktrees
  * dev-342-fix  apps  branch feat/auth  thor  claimed @thor  dirty 2
engram memories
  - [decision] Auth token rotation  auth  apps · 2026-12-23 14:00
      Rotate access tokens after login and invalidate refresh families.
  +3 hidden
opencode todos
  - [ ] Add the auth token regression test  — Auth middleware  high
sessions
  - Auth middleware refactor  thor  2026-12-28 11:20 · dev-342-fix · apps
```

Use `--brief` for a compact plain-Markdown context pack — the payload for a session-start hook or for pasting into an agent — and `--json` for pipelines. The MCP tool `hemogram_focus` exposes the same view with `query`, `project` and `limit` arguments.

```sh
hemogram focus --project apps --brief          # context pack at session start
hemogram focus "migration plan" --brief        # topic-scoped pack across projects
```

The same project focus is the third TUI view (`3` / `f`).

---

## Worktree radar

`hemogram worktrees` answers one question before an agent opens another branch: **“is anyone already working on this, and where?”**

It finds candidates in the OpenCode and Engram session directories, then reads each existing worktree with Blood's own read-only git library (`pkg/git`: refs, index and working-tree status, `.gitignore` via `pkg/walk`). No `git` binary is spawned and nothing in the repository is written.

Candidates whose path no longer exists, or that have had no session activity for `radar_prune_days` (default 90), are pruned before the git scan; pass `--all` (CLI) or `all: true` (MCP) to scan every candidate instead.

```console
$ hemogram worktrees --project apps
Hemogram worktrees · 2026-12-23 15:20 · active within 120m · stale after 14d
1 active · 2 dirty · 1 stale · 2 findings

findings
  ! overlap   apps  task-142-pagination-fix -> task-150-copy-review  1 shared: src/reports/table.ts
  ! same_task apps  task-142-pagination-a -> task-142-pagination-b  both target task-142

== apps
  * task-142-pagination-fix  branch feat/task-142  opencode  last 2h  odin  dirty 3 (1 staged, 1 unstaged, 1 untracked)
      files: src/reports/table.ts, src/api/pagination.ts (+1 more)
  - task-150-copy-review  branch fix/copy  claude  last 5d  dirty 1 (1 unstaged)  stale
      files: src/reports/table.ts
  - cosmic-orchid  branch feat/audit  mixed  last 9d  clean
```

| Concept | Rule |
| --- | --- |
| **active** (`*`) | Last session activity within `active_minutes` (default 120). |
| **dirty** | Changed files that are not hidden (`.claude/`, `.env`) and not untracked directories (generated output). |
| **overlap** | Two worktrees of the same project with at least one shared dirty path. |
| **same_task** | Two worktrees whose slugs share an issue key (`dev-342-*` → `dev-342`). |
| **stale** | Dirty worktree with no session activity for `stale_days` (default 14). |
| **pruned** | Missing path or idle longer than `radar_prune_days` (default 90); skipped before the git scan unless `--all`. |
| **path missing** / **not a git worktree** | Shown explicitly instead of silently dropping the candidate. |

The radar is also exposed as the MCP tool `hemogram_worktrees`, so an agent can call it before creating a branch. Full data is available with `--json` (counts, branches, paths, per-file list up to 64 entries, findings with details).

A radar without a way to reserve the next task only warns. **Claims** close that gap.

---

## Claims

A claim is a short-lived lease on a `(project, task)` pair, optionally held by an agent, stored in Hemogram's own state file — the only file it ever writes:

```text
~/.local/state/hemogram/claims.json      # override with state_dir or HEMOGRAM_STATE_DIR
```

```console
$ hemogram claim dev-342-fix --project apps --agent thor --note "pagination refactor"
claimed apps/dev-342-fix for @thor until 2026-12-27 23:53

$ hemogram claim dev-342-other --project apps --agent odin
hemogram: apps/dev-342-other is already claimed by @thor (3h 59m left); use --force to take it over

$ hemogram claims
Hemogram claims · 2026-12-27 23:23 · 1 active
  apps  dev-342-fix  @thor  until 2026-12-27 23:53 (3h 59m left)  pagination refactor

$ hemogram release dev-342-anything --project apps --agent thor
released 1 claim(s) for apps/dev-342-anything
```

| Rule | Behavior |
| --- | --- |
| **Matching** | Same project and same task, or the same issue key (`dev-342-fix` and `dev-342-copy` both target `dev-342`). |
| **Lease** | Expires after `--ttl-minutes` (default `claim_ttl_minutes`, 240 = 4 h). Expired claims are ignored and pruned on the next write. |
| **Renew** | Claiming again as the same agent replaces its previous claim and restarts the lease. |
| **Conflict** | A live claim held by another agent refuses the claim (exit code 1) and names the holder and remaining time. `--force` replaces it. |
| **Release** | `hemogram release <task> --project P [--agent A]`; omitting `--agent` releases whatever agent holds it. |
| **Radar** | `hemogram worktrees` lists active claims and marks matching worktrees `claimed @agent until …`. |
| **Write scope** | Only `claims.json`, written atomically. OpenCode, Engram, the vault and git stay read-only. |

Typical agent loop: `hemogram_worktrees` → `hemogram_claim` → work in the worktree → `hemogram_release` (or let the lease expire).

---

## Terminal UI

`hemogram tui` is a full-screen, keyboard-driven view over the same data, built with Blood's own [`pkg/tui`](https://github.com/anomalyco/blood/tree/dev/pkg/tui) (retained-frame, whole-cell layout; no browser, no GPU, no extra runtime). On start it shows an inline loading splash — a braille spinner while it reads OpenCode, Engram and Obsidian, then live `scanning worktrees n/total` progress as each worktree is inspected — before switching to the alternate screen. It needs an interactive terminal; when stdin or stdout is not a TTY it prints a hint and exits with code 2.

```text
  ◆ HEMOGRAM  projects  radar  focus                                       2026-12-28 00:27

  ╭────────────────────────────────────╮  ╭──────────────────────────────────────────────────────────────╮
  │ PROJECTS                         8 │  │ ◆ apps  /home/dev/workspace/apps                             │
  │                                    │  │                                                              │
  │  ▸ apps                            │  │ WORKTREES                                                    │
  │       3 wt · 2 todos · 1 due       │  │   ● dev-342-fix    opencode    4 sessions    last 15:00      │
  │                                    │  │       odin (plan)    claimed @odin    Pagination audit       │
  │    ledger                          │  │   ● dev-357-copy    claude    3 memory sessions    last 1d   │
  │       1 wt · 1 due                 │  │                                                              │
  │                                    │  │ RECENT SESSIONS                                              │
  │                                    │  │   2026-12-23 15:00    odin (plan)    gpt-5.5    dev-342-fix  │
  │                                    │  │                                                              │
  │                                    │  │ MEMORY (Engram)    1 review due                              │
  │                                    │  │   2026-12-23 10:00    decision    Keep cursor pagination     │
  ╰────────────────────────────────────╯  ╰──────────────────────────────────────────────────────────────╯

  j/k  move   PgUp/PgDn  scroll   home/end  top/bottom   tab/1-3  view   r  refresh   q  quit      loaded
```

| Area | What it shows |
| --- | --- |
| **projects** view | Bordered project sidebar (worktrees, open todos, due reviews on a second line, selected row highlighted) and a detail panel: two-line worktree rows with claim badges, then recent sessions, Engram memories, OpenCode todos, notes and vault tasks, separated by blank lines. |
| **radar** view | Active claims, two-line collision findings (`overlap`, `same_task`) and every worktree with branch, runtime, claimed/dirty/stale state on the first line and details/files below. |
| **focus** view | The selected project's focused context: active claims and worktrees, Engram memories (review-due first), OpenCode todos, vault tasks, recent sessions and notes, with `+N hidden` counts for trimmed noise. |

| Key | Action |
| --- | --- |
| `j` / `↓`, `k` / `↑` | Move the project selection (projects and focus views). |
| `PgDn` / `d`, `PgUp` / `u` | Scroll the detail, radar or focus pane. |
| `Home` / `g`, `End` | Jump to the top / bottom. |
| `Tab` (or `1` / `2` / `3`, `f`) | Cycle **projects** → **radar** → **focus**. |
| `r` | Reload every source and rebuild the radar (claims included). |
| `q`, `Esc`, `Ctrl-C` | Quit. |

The UI is covered by headless `tui.TestApp` tests (drawing, view switching, selection, scrolling and refresh keys) that never need a real terminal.

---

## MCP server

`hemogram mcp` speaks newline-delimited JSON-RPC 2.0 on stdin/stdout — the MCP stdio transport. Register it like any other local MCP server in `opencode.json` (OpenCode 2.x layout):

```json
{
  "mcp": {
    "servers": {
      "hemogram": {
        "type": "local",
        "command": ["/home/you/.local/bin/hemogram", "mcp"],
        "enabled": true
      }
    }
  }
}
```

| Tool | Arguments | Returns |
| --- | --- | --- |
| `hemogram_resume` | `project?`, `limit?` | Journal + worktrees, sessions, memories, todos, notes, tasks per project. |
| `hemogram_focus` | `query?`, `project?`, `limit?` | Focused context: active claims, worktrees, ranked Engram memories with snippets, todos, tasks, sessions, notes and hidden counts. |
| `hemogram_usage` | `days?` | Cost, tokens and runs per project, agent role and model. |
| `hemogram_tasks` | `project?`, `since?` | Open vault checkboxes, dated notes first. |
| `hemogram_worktrees` | `project?` | Worktree radar: branch, dirty status, collision findings, active claims. |
| `hemogram_claims` | `project?` | Active claims from `claims.json`. |
| `hemogram_claim` | `project`, `task`, `agent?`, `note?`, `ttl_minutes?`, `force?` | Reserve a task or issue key; refuses a live claim held by another agent unless `force: true`. |
| `hemogram_release` | `project`, `task`, `agent?` | Release matching claims. |
| `hemogram_health` | — | Source status, sizes, free pages, warnings. |

Every reply is plain text wrapped as one MCP text content block; `tools/call` for an unknown tool returns `isError: true`. `hemogram_claim` and `hemogram_release` are the only tools with a side effect, and it is limited to Hemogram's own claims file.

<details>
<summary>Smoke test without an OpenCode session</summary>

```sh
printf '%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"smoke","version":"0"}}}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' \
  '{"jsonrpc":"2.0","method":"notifications/initialized"}' | hemogram mcp
```

</details>

---

## Configuration

Everything is optional. Precedence: defaults → `~/.config/hemogram/config.toml` → environment variables.

```toml
# ~/.config/hemogram/config.toml
# opencode_db = "~/.local/share/opencode/opencode.db"
# engram_db = "~/.engram/engram.db"
# vault = "~/Documents/MyVault"      # auto-detected under ~/Documents when omitted
# daily_folder = "Daily Notes"
# active_minutes = 120               # worktree radar: activity window
# stale_days = 14                    # worktree radar: dirty worktrees older than this are stale
# radar_prune_days = 90              # worktree radar: skip candidates idle longer than this (--all to include)
# state_dir = "~/.local/state/hemogram"  # claims.json and vault_index.json live here
# claim_ttl_minutes = 240            # default lease length for hemogram claim
# vault_cache = true                 # persisted note index; false forces a full re-parse every run

# Agent names recorded by OpenCode → roles shown next to them.
[roles]
odin = "plan"
thor = "build"
heimdall = "review"

# Match Obsidian notes to a project: folders by path prefix, keywords by note title (case-sensitive).
[projects.apps]
folders = ["apps/**", "meeting-notes/**"]
keywords = ["TASK-", "Reports"]
include_transcripts = true          # opt-in: surface this project's Hex voice transcripts as meetings
```

| Environment variable | Overrides |
| --- | --- |
| `HEMOGRAM_OPENCODE_DB` | OpenCode database path |
| `HEMOGRAM_ENGRAM_DB` | Engram database path |
| `HEMOGRAM_VAULT` | Obsidian vault path |
| `HEMOGRAM_CONFIG` | Config file path |
| `HEMOGRAM_STATE_DIR` | Directory holding `claims.json` and `vault_index.json` |
| `HEMOGRAM_RADAR_PRUNE_DAYS` | Worktree radar idle-prune window (days) |
| `HEMOGRAM_NO_SPINNER` | Non-empty disables the CLI loading spinner on stderr |
| `HEMOGRAM_NO_VAULT_CACHE` | Non-empty disables the vault note cache (always re-parses) |

Notes are assigned to a project by its rule when one exists, otherwise by the lowercase project key appearing in the note path or title. Keywords are case-sensitive so acronyms such as `TASK-` do not match words like `task-list`. Daily notes are read by their file name (`YYYY-MM-DD.md` or `YYYY-MM-DD ...md`) anywhere under `daily_folder`.

---

## Vault scoping & meetings

A project's `folders` rule matches at a **path-segment boundary**: `apps/**` matches `apps/x.md` and `apps/meeting-notes/x.md`, but never `other-apps-archive/x.md`. The recommended vault layout keeps each project under its own top-level folder, with a dedicated meeting notes subfolder:

```
MyVault/
  apps/
    meeting-notes/
      2026-12-23 standup.transcript.md
    sprint.md
  finance/
    plan.md
```

Hex voice transcripts (`*.transcript.md`) are always invisible: their body is never read and they never appear as notes or tasks. A project can opt in to listing them as **metadata only** (title and date, never the body) with `include_transcripts = true` on its folder rule; they then appear as `meetings` nested under that project in `hemogram resume` and `hemogram focus` (CLI, `--json`/`--jsonl`, MCP, and `focus --brief`), and only for notes matched by that project's `folders` (keywords never apply to transcripts).

`hemogram` keeps a persisted index of parsed notes (`vault_index.json` in `state_dir`) so unchanged files are not re-parsed on every run; a missing, corrupt or mismatched cache just means a full rebuild, never a crash. Per note, the cache stores only its relative path, modified time and byte size (the staleness key), title, date, daily flag, and the open task text and tags parsed from its checklist items — never the full note body, and never transcripts (`*.transcript.md` files are always listed as metadata only, never cached or read). Staleness is keyed on modified time and byte size, not content: a note rewritten with the same two values is reused stale until one of them changes — an accepted trade-off, not a bug. Disable the cache with `vault_cache = false` in the config file, `HEMOGRAM_NO_VAULT_CACHE` in the environment, or by deleting `vault_index.json`, which forces a full rebuild on the next run.

---

## Terminal colors

Human output uses a **red** (Blood) and **violet** palette with bold structure and dim secondary text:

| Element | Color |
| --- | --- |
| Project headers, section titles, models, memory kinds, note paths, tags, `claude` runtime | violet |
| Journal header, worktree slugs, `opencode` runtime, topic keys, findings, high priority, unavailable sources | red |
| Costs and `ok` / `clean` | green |
| Roles, review-due flags, warnings, priorities, stale | yellow |
| Dates, counts, paths, checkboxes, secondary text | dim |
| Active markers, tool titles, headings | bold |

```sh
hemogram resume --limit 2              # colored automatically in a terminal
hemogram usage --days 30 --color=always | less -R
hemogram worktrees --no-color          # plain text
```

- `auto` (default) colors only when stdout is a terminal, `NO_COLOR` is unset and `TERM` is not `dumb`. `always` paints through a pipe; `never` disables.
- `brief`, `focus --brief`, `--json`, `--jsonl` and MCP replies are **never** colored — the brief stays clean Markdown to paste into an agent session.
- Plain output is byte-for-byte the colored output with escape sequences stripped (a unit test enforces it).

---

## Health

`hemogram health` reports sizes, schema detection and warnings:

```console
Hemogram health: ok

opencode  ok  /home/you/.local/share/opencode/opencode.db
  11.4 GB file · 2.9 GB used · 8.4 GB free (74%) · schema session_v2 · 2830 sessions · 351 open todos
engram    ok  /home/you/.engram/engram.db
  124.7 MB file · 8248 observations · 5851 memories · 183 review due
vault     ok  /home/you/Documents/MyVault
  605 notes · 1315 open tasks · latest daily 2026-12-23

warnings
  - opencode.db is 74% free pages (~8.4 GB reclaimable with an offline VACUUM)
  - 183 Engram memories are due for review
```

The file size and free-page ratio come from the 100-byte SQLite header, read with one positioned read — the database is never scanned for this. Hemogram does not run `VACUUM`; that needs an exclusive lock and should be done with OpenCode closed.

---

## Project layout

| File | Role |
| --- | --- |
| `opencode.blood` | Read-only `bsqlite` adapter: sessions + project base, worktree split, open todos, model id from the JSON column. |
| `engram.blood` | Read-only `bsqlite` adapter: memories (no `session_summary`), review-due flags, worktree session directories. |
| `vault.blood` | Recursive markdown scan (`std.sys.Fs`): notes, daily notes, `- [ ]` checkboxes, `#tags`, opt-in transcript metadata. |
| `vault_cache.blood` | Persisted note index (`<state_dir>/vault_index.json`): staleness by mtime+size, per-note title/date/daily-flag/open-tasks only, never the note body or transcripts. |
| `radar.blood` | Worktree radar: candidates from both databases, branch and status via `pkg/git`, overlap and `same_task` findings, claim badges, idle/missing pruning with `--all` to opt out. |
| `wizard.blood` | Pure step machine behind `hemogram init`'s interactive setup wizard; `Config.to_toml` and preview rendering, config backup on overwrite. |
| `claims.blood` | Worktree claims: leases in `<state_dir>/claims.json`, issue-key matching, conflict/force rules, atomic save. |
| `focus.blood` | Focus engine: ranks and trims claims, worktrees, Engram search hits, todos, tasks, sessions and notes per project/query. |
| `tui_screen.blood` | `hemogram tui`: `pkg/tui` view with project sidebar + detail, scrollable radar and focus views; headless-tested state and key handling. |
| `config.blood` | Defaults, TOML config (`pkg/toml`), vault auto-detection, project rules, agent roles, radar windows. |
| `core.blood` | Aggregation into views: resume, usage, health, tasks. Sorting and totals use integer cents. |
| `model.blood` | `@derive(std.Json)` views shared by `--json` and tests. |
| `style.blood` | Red/violet ANSI palette, `Style` (`plain`/`colored`), `NO_COLOR`/TTY resolution, `strip_ansi`. |
| `render.blood` | Text and Markdown renderers; every function takes a `Style`, so plain output is colored output minus escapes. |
| `mcp.blood` | `pkg/jsonrpc` handler + stdio framing for the MCP server. |
| `main.blood` | CLI parsing and dispatch. |
| `util.blood` | Path, date, time and JSON-string helpers. |

Tests live next to the code (`test "..."` blocks, **109 cases**) and never touch your real databases, your real claims file or your real vault: adapters are exercised against synthetic structs, and the SQLite header parser, worktree splitting, vault parsing, vault cache planning/round-trip, config rules/`Config.to_toml` round-trip, the setup wizard's step machine and config backup, usage/resume/tasks aggregation, radar candidates/findings/pruning, claim leases/conflicts, Engram FTS query building, focus ranking/dedup, focus renderers/brief, TUI drawing/keys via `tui.TestApp` and the JSON-RPC handler are unit-tested.

```sh
blood test          # unit tests
blood check         # types and ownership
blood lint          # style and dead code (dependency advisories may appear)
```

---

## Status and roadmap

`0.6.0` — verified against OpenCode 2.6.7 (`session_v2`), Engram 3.7.0 and an Obsidian vault with 600+ notes.

- [x] Read-only adapters: OpenCode, Engram, Obsidian
- [x] CLI: `resume`, `brief`, `focus`, `usage`, `tasks`, `health`, `init`
- [x] Interactive setup wizard for `hemogram init` (OpenCode/Engram/vault/state-dir prompts, preview, confirmed overwrite with backup)
- [x] Focus engine: query/project context pack with Engram full-text search (trigram FTS5), ranked snippets and hidden-item counts; `--brief` Markdown pack for session-start hooks
- [x] MCP server over stdio (nine tools, including `hemogram_focus`)
- [x] JSON / JSONL output for `bjq`
- [x] Terminal colors (red / violet palette, `--color`, `NO_COLOR`)
- [x] Worktree radar (pure Blood `pkg/git`, collisions, stale dirty worktrees, idle/missing pruning)
- [x] Explicit claims / leases (`hemogram claim` / `release` / `claims`) checked by agents before opening a worktree
- [x] Terminal UI with Blood's `pkg/tui` (`hemogram tui`: projects + radar + focus, live refresh)
- [x] Vault scoping (path-segment folder rules), opt-in meeting transcripts, and a persisted vault note index for large vaults

See [CHANGELOG.md](CHANGELOG.md) for the release history.

---

## License

MIT © 2026 Matías Chacón. Built with [Blood](https://github.com/anomalyco/blood), its `bsqlite`, `jsonrpc`, `toml` and `git` packages.
