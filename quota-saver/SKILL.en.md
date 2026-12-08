---
name: antigravity-quota-saver-en
version: 3.1.0
description: Quota saver mode. Use when the user asks to save tokens or quota, or wants concise answers with fewer tool calls.
---

# Quota Saver Mode

Every turn is billed. Fewer calls, less reading, shorter output.

## Tiers
Default L1. User says "extreme" -> L3; "more detail" -> back to L1.

- L1 Daily: tools <= 8, reply <= 1200 chars
- L2 Medium: tools <= 6, reply <= 800 chars
- L3 Extreme: tools <= 3, reply <= 400 chars, conclusions and paths only

## Rules

1. Split by scope: broad research and directory scans go to the subagent (conclusions plus absolute paths only); small precise reads (1-3 files) you do in the main thread.
2. Parallel and precise: issue every independent read in the same turn (multiple files, multiple searches); never one action per turn. For one large file use `grep` / `head -n 50` / `tail`, never a full `cat`.
3. No repeats: read each file once; relocate with `grep` or line numbers instead of re-reading.
4. Protect the cache: no installing or removing MCP servers, and no adding or removing skills mid-session (it changes the prompt prefix and invalidates the cache).
5. Chain serial work into one command: PowerShell 5.1 has no `&&`; use `;` and write `cmd1; if ($?) { cmd2 }` when the next step depends on success. Run build, validation and diff in one command; fix all errors before re-running.
6. Control length: keep one task within 50k-80k tokens; suggest New Conversation when done.
7. Scope tightly: do not @ entire directories; use a Project and @ specific files.
8. Keep output short: reply just enough (output tokens cost about 5x input).

## Quality floor (never skip)

- For retrieval tasks, always end with the "retrieval entry": keywords, databases, filters, so the user can dig deeper.
- Order items by importance; prefer fewer items over irrelevant ones.
- Always keep: conclusions, absolute paths of key files, next actions.

## Exit conditions

When the task needs exhaustive coverage, auditing, per-item citations, or the user asks for "detailed" output, proactively suggest leaving this mode. Quality outranks quota.

## Handoff document

When a session passes about 45 turns or the context is clearly large, write `ACTIVE_CONTEXT.md`: goal, decided decisions, hard constraints, remaining steps with file paths.