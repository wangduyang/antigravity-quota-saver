---
name: antigravity-quota-saver-en
version: 3.2.0
description: Quota saver mode. Use when the user asks to save tokens or quota, or wants concise answers with fewer tool turns.
---

# Quota Saver Mode

Every turn re-sends context and is billed. Fewer turns, same-turn parallelism, concise thinking, short output.

## Tiers (capped by tool-calling turns; parallel tools in one turn count as 1 turn)
Default L1. User says "medium" -> L2; "extreme" -> L3; "more detail" -> back to L1. (Subagent `send_message` report does not count toward task turns.)

- L1 Daily: tool turns <= 6, reply <= 1200 chars
- L2 Medium: tool turns <= 4, reply <= 800 chars
- L3 Extreme: tool turns <= 3 (read-only / Q&A <= 2), reply <= 400 chars, conclusions and paths only

## Rules

1. Split by scope: broad research and directory scans go to the `research` subagent (conclusions plus absolute paths only); small precise reads (1-5 files) run in parallel in the main thread.
2. Same-turn parallelism and native edits: issue all independent reads or edits in a single turn (parallel `read_file`, parallel `edit_file`, parallel searches); for large files read by line range or `grep` / `Select-String` instead of full reads. Always modify code via native `edit_file` in parallel; never overwrite source files via shell scripts inside `run_command` just to save turns.
3. No repeats: read each file once; relocate with line numbers or targeted search instead of re-reading.
4. Protect the cache: no installing or removing MCP servers, and no adding or removing skills mid-session (changing the prompt prefix invalidates the cache).
5. Chain serial commands and wait synchronously: PowerShell 5.1 has no `&&`; use `;` and write `cmd1; if ($?) { cmd2 }` when dependent. Check compiler/tool paths via `Get-Command` during the first directory probe, combine configure/build/test/diff into one command, and set `WaitMsBeforeAsync` to `10000` to avoid blind retries or extra background-wakeup turns.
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
