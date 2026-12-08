---
name: antigravity-quota-saver-en
version: 3.0.0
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

1. Delegate research, large-file reads and directory scans to the research subagent; ask only for conclusions plus absolute paths. Read directly only for a single precise lookup.
2. Use `grep` / `head -n 50` / `tail` instead of `cat` on large files. Redirect logs to a file, then read around error lines.
3. Read each file at most once; use `grep` to relocate instead of re-reading.
4. Do not install or remove MCP servers, and do not add or remove skills mid-session (it changes the prompt prefix and invalidates the cache).
5. Keep one task within 50k-80k tokens; suggest New Conversation when done.
6. Do not @ entire directories; scope with a Project and @ specific files.

## Quality floor (never skip)

- For retrieval tasks, always end with the "retrieval entry": keywords, databases, filters, so the user can dig deeper themselves.
- Order items by importance; prefer fewer items over irrelevant ones.
- Always keep: conclusions, absolute paths of key files, next actions.

## Exit conditions

When the task needs exhaustive coverage, auditing, per-item citations, or the user asks for "detailed" output, proactively suggest leaving this mode. Quality outranks quota.

## Handoff document

When a session passes about 45 turns or the context is clearly large, write `ACTIVE_CONTEXT.md`: goal, decided decisions, hard constraints, remaining steps with file paths.