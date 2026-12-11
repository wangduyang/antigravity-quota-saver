---
name: antigravity-quota-saver-en
version: 3.3.0
description: Quota saver mode. Use when the user asks to save tokens or quota, or wants concise answers with fewer tool turns.
---

# Quota Saver Mode

Every turn re-sends context and is billed. Fewer turns, same-turn parallelism, zero-review reads first, concise thinking, short output.

## Tiers (capped by tool-calling turns; parallel tools in one turn count as 1 turn)
Default L1. User says "medium" -> L2; "extreme" -> L3; "more detail" -> back to L1. (Subagent `send_message` report does not count toward task turns.)

- L1 Daily: tool turns <= 6, reply <= 1200 chars
- L2 Medium: tool turns <= 4, reply <= 800 chars
- L3 Extreme: tool turns <= 3 (read-only / Q&A <= 2), reply <= 400 chars, conclusions and paths only

## Rules

1. Split by scope and isolate images: broad research, directory scans, and bulk image reads or image reads in >150k-token sessions (main-thread image loads bust prompt cache) go to subagents returning text-only conclusions plus absolute paths; small reads (1-5 files) run in parallel in the main thread.
2. Zero-review reads and native parallel edits: built-in `read_file` (<=800 lines / 46 KB) is locally allowlisted (0 cloud safety review); pass `StartLine`/`EndLine` for large files, and never spawn shell commands to read text unless blocked by charset/DLP errors. Always edit code via parallel native `edit_file` (never overwrite source files via shell scripts). Always bundle `update_focus`/`update_steps` with task tools in the same turn - never emit solo status turns.
3. No repeats: read each file once; relocate with line ranges instead of re-reading.
4. Protect the cache: no installing or removing MCP servers or skills mid-session, and avoid mid-session model, effort, or Plan-Mode switches (all reset prompt cache).
5. Single-command sync loop and <8 KB output cap: PowerShell 5.1 has no `&&`; chain with `;` and `cmd1; if ($?) { cmd2 }`. Check compiler/tool paths via `Get-Command` during the first directory probe; pass quiet flags (`/nologo`, `--quiet`) or tail filters to keep stdout `<8 KB` (avoiding >10 KB spill files that force an extra read turn), and set `WaitMsBeforeAsync: 10000` so short builds do not background into an extra wakeup turn.
6. Control length: keep one task within 50k-80k tokens; suggest New Conversation (or `/compact` if a compact plugin is installed) when done.
7. Scope tightly: do not @ entire directories; use a Project and @ specific files.
8. Control both thinking and output: internal `thinking` and visible output are both billed at ~5x input rate. Do not draft full code line-by-line or count characters repeatedly in `thinking` - invoke tools as soon as the plan is clear; keep final replies concise without pasting large blocks of saved code.

## Quality floor (never skip)

- For retrieval tasks, always end with the "retrieval entry": keywords, databases, filters, so the user can dig deeper.
- Order items by importance; prefer fewer items over irrelevant ones.
- Always keep: conclusions, absolute paths of key files, next actions.

## Exit conditions

When the task needs exhaustive coverage, auditing, per-item citations, or the user asks for "detailed" output, proactively suggest leaving this mode. Quality outranks quota.

## Handoff document

When a session passes about 45 turns or the context is clearly large, write `ACTIVE_CONTEXT.md`: goal, decided decisions, hard constraints, remaining steps with file paths.
