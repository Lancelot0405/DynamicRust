# AI Plan Usage on the Island: Design

Date: 2026-12-08
Status: draft, awaiting approval

## Intent

The user codes mostly with Claude Code (Claude Pro/Max plan) and Codex (ChatGPT plan).
Both plans have rolling usage limits: a 5-hour window and a weekly window. Today the
user only finds out they are near a limit when a tool refuses. They want to **glance at
the island and see how much of each plan is left (in %)**, so they can pace work and
pick which tool to use before hitting a wall.

## Goals

- Show **remaining %** (100 − used) for both windows (5-hour, weekly) of:
  - the **Claude** plan, as reported by Claude Code;
  - the **Codex** limits of the ChatGPT plan, as reported by the Codex CLI's session logs.
- **Collapsed pill:** a compact readout of the 5-hour remaining % for each provider,
  toggled like the existing CPU · RAM readout.
- **Expanded island:** a new 5th panel "AI" with all four windows as bars, the reset
  countdown for each, and how fresh the data is.
- **Target: the user's own Fedora Linux machine**, with `claude` and `codex` run natively in a
  terminal (not in a container or VS Code's extension panel). Parsers, data model and UI live in
  shared code (`src/ui.rs`, a new platform-neutral module), so Windows/macOS get most of it for free,
  but only Linux is built, tested end to end and supported in this scope.

## Non-goals

- ChatGPT web/app chat message caps (no source exposes them). Only Codex limits are shown.
- API billing, token counts or cost estimates.
- Usage done only on claude.ai web: it is shared with the Claude Code limit, but the
  number only refreshes when Claude Code next runs. Shown as "updated N min ago", not fixed.
- Low-limit alert popups (option ③ in the discussion). Possible follow-up, not in this scope.
- Windows- and macOS-specific Connect work: Git Bash/PowerShell quoting, the MSIX execution alias,
  macOS bundle paths. Code must still compile and pass clippy on those targets (the Connect button may
  be Linux-only there), and the notes below on those platforms are kept for a later round.

## Anti-goals (a failure even if it works)

- **Reading OAuth tokens or credential files, or calling any usage endpoint**
  (`api.anthropic.com/api/oauth/usage`, `chatgpt.com/backend-api/wham/usage`).
  Anthropic's Claude Code legal page forbids using Free/Pro/Max OAuth tokens in any other
  product or tool. The feature makes **zero network requests**.
- Breaking or silently replacing a status line the user already has in Claude Code.
- Losing or reformatting unrelated keys in `~/.claude/settings.json`.
- Measurable idle CPU. The app advertises 0.00% idle CPU. No tight polling or full-file
  re-parsing on a timer.
- A `--claude-statusline` run that is slow or prints errors into Claude Code's UI.

## Constraints

- Pure Rust, minimal dependencies, in keeping with the project (no HTTP/TLS crates).
  Adding a small pure-Rust zstd *decoder* (e.g. `ruzstd`) is acceptable if needed (see Codex reader).
- `cargo clippy --all-targets -- -D warnings` must pass on Windows, Linux and macOS targets.
- UI strings in EN / VI / 中文 via `src/i18n.rs`.
- Windows release builds use `windows_subsystem = "windows"` and a single-instance mutex
  (`win_app.rs`). The CLI mode must run **before** the mutex and any window/UI setup, and must
  work when launched with piped stdin/stdout by Claude Code (Git Bash or PowerShell).
- On Linux, Claude Code runs the status line command through the user's shell; the absolute path of
  the running binary (`/proc/self/exe`) is used, single-quoted if it contains spaces.
- The Linux release ships as a portable binary (`rustamic` from a tarball). If it is moved, the
  re-point-on-start rule below applies.
- `PRIVACY.md` must be updated: the app now reads two local files (below); still nothing leaves the device.

## Approaches considered

| | Approach | Trade-off |
|---|---|---|
| **A (chosen)** | Claude Code pushes its own `rate_limits` to the island through its status line; the island reads Codex's local session logs. | No tokens, no network, documented Claude source. Numbers refresh only while Claude Code / Codex are used. |
| B | Island reads the users' OAuth tokens and calls the usage endpoints. | Always fresh, includes claude.ai web use. Violates Anthropic's terms for the Claude side; endpoints undocumented; privacy policy rewrite. |
| C | Claude via A, Codex via its endpoint. | Fresher Codex numbers, but keeps an undocumented, token-based path. |

The user picked **A**: they need the numbers while coding, which is exactly when they refresh,
and it carries no account risk.

## Design

### 1. Claude bridge: the app as Claude Code's status line

Claude Code runs the configured `statusLine.command` after each assistant message (and at
session start, on `/compact`, and when a rate-limit window reaches `resets_at`), passing JSON
on stdin. For Pro/Max/Ultra subscribers, after the first API response in a session, it includes:

```json
"rate_limits": {
  "five_hour": { "used_percentage": 23.5, "resets_at": 1738425600 },
  "seven_day": { "used_percentage": 41.2, "resets_at": 1738857600 }
}
```

`used_percentage` is 0–100. `resets_at` is Unix epoch seconds. Each window may be absent on its own.

New CLI mode: `dynamic-rust --claude-statusline` (dispatched at the top of `main` on all platforms):

1. Read all of stdin (bounded, e.g. 1 MiB).
2. If `rate_limits` holds at least one window, atomically write (temp file + rename) a small
   JSON file in the app's data directory (same folder as `config.json`), e.g.
   `ai-usage-claude.json`: `{ five_hour: {used, resets_at}?, seven_day: {used, resets_at}?, updated_at }`.
   If neither window is present, **do not overwrite** the previous file.
3. If a chained command is configured (see §2), run it through the same shell convention,
   pass it the identical stdin bytes, and forward its stdout and exit code.
   Otherwise print one short line, e.g. `Claude 5h 77% · week 59% left` (localized not needed).
4. Never print errors to stdout; exit 0 unless the chained command fails. Target well under 100 ms.

### 2. Connecting Claude Code (Studio)

In Rustamic Studio, a new "AI usage" section with:

- **Connect Claude Code** button:
  1. Back up `~/.claude/settings.json` to `settings.json.rustamic-bak` (if the file exists).
  2. Parse it as generic JSON. If `statusLine.command` exists and is not already ours, save it
     in Rustamic's config as `claude_statusline_chain` (and its `padding`).
  3. Set `statusLine` to `{ "type": "command", "command": "<this exe> --claude-statusline" }`,
     keeping `padding` / `refreshInterval` if they were set. Keep every other key and their order
     (use `serde_json`'s `preserve_order` feature or equivalent).
  4. Path rules: forward slashes, quoted if it contains spaces (Claude Code runs it via Git Bash
     on Windows when present, else PowerShell; backslashes fail silently under Git Bash).
     For the MSIX build, use an app execution alias declared in `AppxManifest.xml`
     instead of the protected `WindowsApps` path.
- **Disconnect** button: restore the previous `statusLine` (or remove it if there was none).
- Status text: "Connected · last data N min ago" / "Not connected" / "Connected, waiting for
  first Claude Code reply".

The connect action only touches the user-level `~/.claude/settings.json`. A project-level
`statusLine` would override it; the Studio status text should mention that when no data arrives.

### 3. Codex reader

- Sessions live under `$CODEX_HOME/sessions/` (default `~/.codex/sessions/`), in
  `YYYY/MM/DD/rollout-*.jsonl`, possibly `.jsonl.zst` in newer versions.
- Find the most recently modified rollout file (scan the newest date directories first).
- Read it from the end for the last line with `type == "event_msg"`, `payload.type == "token_count"`
  and a non-null `payload.rate_limits`.
- `rate_limits.primary` / `rate_limits.secondary`, each `{ used_percent, window_minutes, resets_at }`.
  Accept the camelCase aliases seen in the wild (`usedPercent`, `windowDurationMins`, `resetsAt`).
  Identify 5-hour vs weekly by `window_minutes` (300 / 10080) when present, else by position
  (primary = 5-hour, secondary = weekly).
- Freshness = that line's `timestamp`, else the file's modified time.
- The format is not officially documented: unknown shapes must degrade to "no data", never panic.

### 4. Island data flow

- A low-frequency reader (on the same background cadence as the existing system stats; the exact
  interval is the builder's call, about 30 s is fine) checks the two sources' modified times and
  re-parses only when they changed.
- Per window: `remaining = clamp(100 − used, 0, 100)`. If `resets_at` has passed, show the window as
  reset (100% remaining, marked "reset") until new data arrives.
- Data model shared by both providers: `{ five_hour: Option<Window>, weekly: Option<Window>, updated_at }`.

### 5. Collapsed pill (①)

```
│ 🎵 · 12:30 · 🔋 · ✳ 77% · ◎ 59% │      5-hour remaining: Claude, Codex
```

- New config flag `show_ai_usage` (default `false`; turned on by Connect, or manually).
- Each provider's token appears only if it has data. Both missing: nothing is drawn.
- Colour: normal above 25% remaining, amber at 25% or below, red at 10% or below.
- Hidden when the lyrics pill is shown, same as the other right-side widgets.

### 6. Expanded panel "AI" (②)

```
┌ [Media][Focus][Shelf][Perf][AI] ───────────┐
│ Claude  5h     ███████░░░ 77% · reset 2h14 │
│         Week   ██████░░░░ 59% · reset Thu   │
│ Codex   5h     █████████░ 92% · reset 4h01 │
│         Week   ████░░░░░░ 38% · reset Sun   │
│                         updated 3 min ago   │
└─────────────────────────────────────────────┘
```

- New `ExpandedPanel::Ai`, placed after `Perf` in the panel cycle and page dots; shown only when
  `show_ai_usage` is on.
- Reset label: countdown under 24 h ("2h14"), weekday beyond.
- Freshness per provider, dimmed when older than a few hours.
- Empty states: "Connect Claude Code in Studio" / "No Codex sessions found".

### 7. Tests

Unit tests (no network, no real home directory) for:
- status line JSON → stored file, including missing windows and absent `rate_limits`;
- Codex line parsing: snake_case, camelCase, missing windows, unknown shapes, null `rate_limits`;
- window classification and the "reset passed" rule;
- `settings.json` connect/disconnect: no prior status line, existing foreign status line (chained),
  already connected (idempotent), other keys and their order preserved.

## Decisions made by the designer (open to correction)

- The app exe itself is the status line bridge (no extra script or `jq` needed on Windows).
- An existing status line is chained, not replaced.
- Pill shows the 5-hour number, but its **colour follows the worse of the two windows**, so a
  nearly used-up week can't hide behind a healthy 5-hour figure. Full detail is in the AI panel.
- Feature off by default; Connect turns it on.
- `settings.json` is rewritten through a `serde_json` round trip (`preserve_order`, 2-space pretty
  print). Keys and order are kept; whitespace and number formatting may be normalized, as Claude Code's
  own `/config` writes do. The `.rustamic-bak` backup holds the exact original.
- **If the exe moves or is removed:** on every start, the app re-points `statusLine.command` to its
  current path if it was connected. The chained original command and the backup are stored in
  `~/.claude/` (next to `settings.json`), not in the app's data folder, so they survive an MSIX
  uninstall, and the README tells users to press Disconnect before uninstalling. A shell-level
  fallback is not built: its quoting differs between Git Bash and PowerShell and it adds risk for a rare case.
- One account per tool. If `CLAUDE_CONFIG_DIR` / `CODEX_HOME` are set, they are honoured;
  multiple simultaneous accounts are not supported.
- On Windows the command's quoting follows the shell Claude Code will use: Git Bash if installed
  (detected the same way Claude Code does), else PowerShell, where a quoted path is written as
  `& "<path>" --claude-statusline`. Avoiding quotes altogether (a path without spaces, or the MSIX
  alias) is preferred when possible.

## Left to the builder

Exact glyphs and colours, pixel layout and panel height, file names, the reader's interval,
the zstd crate (or whether `.zst` is needed at all once a real Codex log is checked),
and how the chained command is spawned on each OS.
