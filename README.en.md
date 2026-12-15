# Google Antigravity Quota Saver · Antigravity 省额度 Skill

[简体中文](README.md) | **English**

> **A zero-dependency quota-saving skill (`v3.3.0`) for [Google Antigravity](https://antigravity.google)**: combines **L1 / L2 / L3 tool-turn budgets**, **zero-cloud-review native `read_file` routing**, **same-turn parallel native editing**, **`<8 KB` terminal stdout spill prevention**, **long-session image isolation**, and **dual `thinking` + output control** — cutting context re-read turns, hidden cloud safety reviews, and 5× high-cost output tokens while maintaining a 100% pass rate on code builds and unit tests.
>
> Four-tier A/B benchmark on a real C++17 project: **total token throughput -43.9% to -51.6%, tool steps -40.7% to -59.3%, model turns -43.8% to -50.0%, weighted quota cost -26.0% to -30.7%**, with a **100%** unit-test pass rate across all four tiers.

Core principle in one sentence: **Quota cost = (Conversation history length × Turns) + (5× high-priced `thinking` & responses) + (Background cloud safety reviews & prompt-cache invalidation)**. The key to saving quota is **fewer turns, same-turn parallelism, zero-review native reads first, concise thinking, concise output, and strict cache protection**.

[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Version](https://img.shields.io/badge/version-v3.3.0-orange)](quota-saver/SKILL.en.md)
[![Platform](https://img.shields.io/badge/platform-Google%20Antigravity-blue)](https://antigravity.google)
[![Quota](https://img.shields.io/badge/quota-%2D31%25-brightgreen)]()
[![Tool steps](https://img.shields.io/badge/tool%20steps-%2D59%25-brightgreen)]()
[![Turns](https://img.shields.io/badge/turns-%2D50%25-brightgreen)]()
[![Tokens](https://img.shields.io/badge/tokens-%2D52%25-brightgreen)]()

---

## What is this

Google Antigravity bills quota by **tokens**, and its context management currently has **automatic compaction with no official manual `/compact` command** (see [Why quota drains so fast](#why-quota-drains-so-fast) below). This repository provides a pure Markdown **Skill** (only 41 lines, zero external runtime dependencies) that installs directly into Antigravity and aligns agent behavior with host-level mechanics to minimize token throughput and weighted quota cost without sacrificing engineering quality.

Keywords: `Antigravity` `Google Antigravity` `quota saver` `token saver` `skill` `AI agent cost optimization` `L1 L2 L3` `prompt cache`

---

## Benchmark Results (C++17 Feature + Unit-Test Build · 4-Tier A/B Test)

**Experimental setup**:
- **Task**: In an existing 8-file C++17 / CMake project (`StudentGradeManager`), add `std::optional<double> courseMedian(const std::string& course) const` to `GradeBook` (compute the median score for a given course; average the two middle values for an even count; return `std::nullopt` if no student is enrolled), add unit tests covering odd count, even count, and empty enrollment, compile with zero MSVC `/W4` warnings, and pass `ctest`.
- **Controlled variables**: Same model (`Gemini 4 Carbon Medium`), byte-identical isolated project directories, concurrent execution via isolated subagents. **All four tiers compiled with zero warnings and passed 100% of unit tests (`All tests passed.`).**

### 1. Token & Quota Savings (Measured from Logs)

| Tier | Planner Turns (`PLANNER`) | Tool Steps (`GENERIC`) | Compact Log `transcript.jsonl` | Full Log `transcript_full.jsonl` | Total Token Throughput (`in+cache+out`) | vs. Baseline (Weighted Quota) |
|---|---|---|---|---|---|---|
| **Baseline (No Skill)** | 16 turns | 27 steps | 68,396 B | 69,195 B | 506,684 | Baseline |
| **L1 Daily (≤6 tool turns)** | **8 turns (-50.0%)** | 16 steps (-40.7%) | 43,869 B (-35.9%) | 49,740 B (-28.1%) | **245,233 (-51.6%)** | **-26.5% saved** |
| **L2 Medium (≤4 tool turns)** | 9 turns (-43.8%) | **11 steps (-59.3%)** | **36,482 B (-46.7%)** | **42,215 B (-39.0%)** | 275,921 (-45.5%) | **-30.7% saved*** (raw -18.6%) |
| **L3 Extreme (≤3 tool turns)** | 9 turns (-43.8%) | 14 steps (-48.1%) | 46,116 B (-32.6%) | 45,228 B (-34.6%) | 284,039 (-43.9%) | **-26.0% saved*** (raw -5.2%) |

### 2. Exact Token Breakdown

Weighted quota formula: **`Uncached Input × 1 + Cache Read × 0.1 + Output (incl. Thinking) × 5`**

| Tier | Uncached Input | Cache Read | 5× Output (incl. Thinking) | **Weighted Quota (Fair\*)** | Weighted Quota (Raw) |
|---|---|---|---|---|---|
| **Baseline** | 65,901 | 434,398 | 6,385 | **141,266** | 141,266 |
| **L1 Daily** | **47,230 (-28.3%)** | **190,484 (-56.1%)** | 7,519 (+17.8%) | **103,873 (-26.5%)** | **103,873 (-26.5%)** |
| **L2 Medium** | 64,549* | 205,383 (-52.7%) | **5,989 (-6.2%)** ⭐ | **97,932 (-30.7%)** ⭐ | 115,032 (-18.6%) |
| **L3 Extreme** | 80,111* | 197,109 (-54.6%) | 6,819 (+6.8%) | **104,487 (-26.0%)** | 133,917 (-5.2%) |

> \*Note: Under concurrent stress testing, L2 step 3 (~19k tokens) and L3 step 20 (~32.7k tokens) each hit a single backend cold-node `cache_read_tokens=0` anomaly. The fair-comparison column normalizes that single step back to standard `0.1×` cache-hit pricing for an apples-to-apples comparison.

**Key findings**:
1. **The primary savings engine is reducing context re-read turns**: cutting tool steps by **40.7%–59.3%** and planner turns by **43.8%–50.0%** slashes historical cache-read tokens by **52.7%–56.1%** (total token throughput down **43.9%–51.6%**).
2. **5× high-cost `thinking` and output stay tightly bounded**: constraining both internal `thinking` (no full code drafts in thought) and visible reply length keeps output tokens steady at `5,989–7,519` (L2 is even **6.2% lower** than Baseline), avoiding thinking bloat when compressing turns.
3. **Multi-file coding has a physical turn floor; L1 / L2 are the sweet spot for development**: C++ engineering requires an irreducible loop of "probe environment & read code → same-turn parallel `edit_file` → compile & run tests" (plus locating the VS toolchain when `cmake` isn't on default `PATH`). Thus L3 lands near L1/L2 in turns on multi-file builds; L3 shines most on pure read-only lookups (≤2 turns) and ultra-brief replies.

### 3. Quality & Accuracy Comparison

| Tier | Functional & Test Accuracy | Preserved | Omitted | Practical Usability |
|---|---|---|---|---|
| **Baseline** | **100%** (MSVC `/W4` zero warnings, `ctest` passed, empty/odd/even covered) | Native `edit_file` per-file diffs, exact line links (`#L31-L33`, etc.), code snippets, full test values & build details | None | Best for detailed code reviews and full archival documentation |
| **L1 Daily** | **100%** (zero warnings, Ninja + MSVC build, `ctest` passed) | Same-turn parallel native `edit_file` (clean UTF-8 & IDE diff), absolute paths of all 3 edited files, core logic, odd/even/empty test cases, verification results & next steps | Repeated code blocks, line-range expansions, verbose probing commentary | **Zero quality loss & most reliable** — recommended default for daily C++ / multi-file dev |
| **L2 Medium** | **100%** (zero warnings, plus extra 1-student odd and dual even assertions, 6 total) | Same-turn parallel native `edit_file`, absolute paths, per-file edit summary, build command & test outcome | Lengthy preamble and code excerpts | **Lossless code/diffs with lowest 5× thinking cost** — best cost-efficiency for coding |
| **L3 Extreme** | **100%** (zero warnings, CMake + MSVC build, `ctest` passed) | Same-turn parallel native `edit_file`, one-line pass verdict, absolute paths of 3 edited files, one-line change summary & re-test command | Algorithm walkthroughs, enumerated test values | **Lossless execution, minimal reporting** — ideal for quick lookups and small one-shot edits |

### 4. Which Tier Should You Pick?

| Scenario | Recommended Tier | Expected Result |
|---|---|---|
| Daily multi-file coding / debugging / build & test | **L1 Daily (default)** or **L2 Medium** | Weighted quota **-26% to -31%**, total throughput **-46% to -52%**, preserves native `edit_file` IDE diffs |
| Quick "what / where / does it work" lookups or tiny edits | **L3 Extreme (say `extreme` / `极限`)** | Read-only ≤2 turns, edits ≤3 tool turns, replies trimmed to verdict + paths |
| Line-by-line security audits, exhaustive enumeration, long formal docs | **Exit Quota Saver (say `detailed` / `详尽`)** | Quality takes priority over quota |

---

## Quick Start

```bash
git clone https://github.com/wangduyang/antigravity-quota-saver.git
cd antigravity-quota-saver
mkdir -p ~/.gemini/config/skills/antigravity-quota-saver
cp quota-saver/SKILL.en.md ~/.gemini/config/skills/antigravity-quota-saver/SKILL.md
```

> Windows path: `C:\Users\<you>\.gemini\config\skills\antigravity-quota-saver\SKILL.md` (or existing `antigravity-saver\SKILL.md`).
> Keep the folder name matching the `name` field in frontmatter.

Chinese version (equivalent rules): `quota-saver/SKILL.md`.

### Activation

Start a **new conversation** and say (or select `/antigravity-quota-saver` from the `/` slash menu if available):

| What you say | Effect |
|---|---|
| `/antigravity-quota-saver` or `quota saver mode` / `省额度模式` | **L1 Daily** (≤6 tool turns, reply ≤1200 chars) |
| `medium` / `中等省额度` | **L2 Medium** (≤4 tool turns, reply ≤800 chars) |
| `extreme` / `极限省额度` | **L3 Extreme** (≤3 tool turns / read-only ≤2 turns, reply ≤400 chars, verdict + paths only) |
| `more detail` / `detailed` (`可以详细点` / `详尽`) | Back to L1 / Exit quota-saver mode |

### How to Verify It's Active

Look for these four behaviors:

1. Broad research and multi-image/long-session image inspection are delegated to subagents; small multi-file reads use same-turn parallel native `read_file` (0 cloud review, no shell for reading text).
2. Code edits use same-turn parallel native `edit_file` (no shell scripts concatenating source files, no standalone status-update filler turns).
3. Build & test steps are chained into a single synchronous command (`WaitMsBeforeAsync: 10000`, quiet/tail-truncated to `<8 KB` to avoid spill-file overhead).
4. Research/search tasks end with a **"Search Entrypoints"** section.

---

## What the Skill Does (`v3.3.0`)

| Rule | What It Saves |
|---|---|
| Delegate research / large directory scans / **long-session & batch image reads** to subagents | Main-thread context growth + **prevents large images from busting prompt cache** |
| **Native `read_file` (≤800 lines) first**; never spawn a shell just to read text | **0 cloud safety reviews** (avoids hidden review overhead triggered by shell commands) |
| Same-turn parallel `read_file` / parallel native `edit_file` (no status-only filler turns) | **Turns** (avoids re-reading 20k–40k cached history every turn) + preserves IDE diffs |
| Read each file once; use `StartLine`/`EndLine` slices for large files | Redundant input and per-turn bloat |
| Never add/remove MCP/skills or switch model / reasoning effort / Plan mode mid-session | **Prompt cache hit rate** (prevents prefix or desktop cache resets) |
| Initial `Get-Command` probe + single synchronous build command (`10000ms`) + **`<8 KB` stdout** | Prevents blind retries, async wakeups, and **>10 KB temp-file spill extra turns** |
| Keep single tasks within 50k–80k tokens; suggest New Conversation / `/compact` when done | Long-session snowballing |
| **Dual control over internal `thinking` and visible output** | **5× high-priced output tokens** |

**Quality floor**: Search/research tasks must end with **"Search Entrypoints"** (keywords / sources / filters) so you can dig deeper yourself; engineering tasks must always keep the verdict, absolute paths of key files, and next actions.

---

## Comparison with Heavy Plugins (e.g. `agy-fast` / `agy-dart`)

Community tools like `agy-fast` and `Antigravity-agy-dart` are **Node.js infrastructure plugins (MCP + Hooks + SQLite)**. They operate at a different layer from this repository — **they do not conflict and can complement each other**:

| Dimension | `antigravity-quota-saver` (This Repo) | MCP / Hook Plugins (`agy-fast` / `agy-dart`) |
|---|---|---|
| **Form & Dependencies** | Pure Markdown Skill (**41 lines, 0 runtime deps, 0 persistent MCP schema tax**) | Node.js daemon + MCP Server + `PreToolUse` Hook + local database |
| **Primary Leverage Layer** | **Top-level model decisions & output budget**: L1/L2/L3 turn tiers, **cutting 5× thinking drafts & reply length** | **Low-level tool batching & hard window guards**: batched search/edit latency reduction, blocking huge logs |
| **Enterprise DLP Compatibility** | Uses Antigravity native `read_file` / `edit_file`, naturally compatible with transparent enterprise DLP encryption | External Node processes & CLI wrappers may trigger ciphertext interception in strict DLP environments |
| **When to Use** | Out-of-the-box for any project size (especially fast daily dev & corporate machines) | Combine with this Skill for massive monorepos or tens-of-MB log debugging |

---

## Why Quota Drains So Fast

### 1. Five Hidden Quota Killers

1. **History snowball × turns**: Every extra tool turn re-sends tens of thousands of historical tokens; collapsing serial probes into same-turn parallel calls immediately halves turn count.
2. **Internal `thinking` drafting full code (5× unit price)**: Output and internal thinking cost ~5× as much as input; unconstrained models often write out full code drafts inside `thinking` before editing multiple files, burning 10k+ expensive tokens in a single step.
3. **Abusing shell commands to read files triggers cloud safety reviews**: Native `read_file` (≤800 lines / 46 KB) uses a local allowlist (0 cloud review), whereas every `run_command` goes through the cloud safety review pipeline with hidden token overhead.
4. **Terminal stdout `>10 KB` spills into an extra turn**: Once command output exceeds ~10 KB, the host dumps it to `output.txt`, forcing the model to spend an extra turn reading the temp file.
5. **Prompt cache invalidation (full-price recomputation)**: Adding/removing MCP or skills mid-session, switching models / reasoning effort / Plan mode, or reading large images directly in a >150k-token main thread busts the prompt cache and reverts subsequent turns to full-price input billing.

### 2. Context Management Landscape (as of Dec 2026)

| Capability | Status |
|---|---|
| **Auto-compaction** | Available, but **cannot be disabled and threshold is not configurable** (frequent community complaints about compacting too early and dropping key constraints) |
| **Official `/compact`** | **Not available.** Absent from the 29 official CLI slash commands; still requested on forums |
| **Community plugin `/compact`** | **Available** via internal compaction hook + `enable-compact-slash-command` experimental flag (e.g. `bettergravity` compact plugin) |
| Related official commands | `/context` (context usage panel), `/fork`, `/rewind`, `/clear` |

Bottom line: **if you installed a compact plugin, `/compact` works**; otherwise you rely on constraining agent behavior and starting fresh conversations promptly.

---

## Version History

| Version | Changes |
|---|---|
| v1 | Initial release, single mode |
| v2 | L1/L2/L3 tiers + quality floor + search entrypoints |
| v2.1 | Added parallel reads and chained shell commands |
| v2.2 | Fixed PowerShell 5.1 syntax, added applicability notes |
| v3.0 | Distilled to 6 minimal rules |
| v3.1 | Restored 8 rules + fixed `&&` syntax |
| v3.2 | Tool-turn tiering + mandatory parallel native `edit_file` + dual `thinking`/reply control + initial env probe & `10000ms` sync build |
| **v3.3** | **Host-level mechanics integrated: zero-review native `read_file` first, `<8 KB` stdout spill guard, long-session image isolation, no status-only filler turns, and no mid-session model/cache resets** |

---

## Advanced: Enterprise DLP Pitfalls

If your machine runs an **enterprise DLP encryption agent** (such as `EstEncrpyDlp`), skill files written by external processes may be encrypted on disk, causing Antigravity to read ciphertext:

| Symptom | Root Cause |
|---|---|
| `invalid frontmatter format` | Reading ciphertext |
| `read_file` reports `binary file (application/octet-stream)` | Same |
| Log shows `skills.go:313 Failed to parse skill file` | Same |
| Reading the file in PowerShell looks normal | PowerShell is on the DLP allowlist |

**Fix: let Antigravity write the file itself.** Say in chat:

```
Read the full content of quota-saver/SKILL.en.md using PowerShell as UTF-8,
then write it to ~/.gemini/config/skills/antigravity-quota-saver/SKILL.md using your file-write tool
as UTF-8 without BOM, and verify with read_file that it reads back as text rather than binary.
```

Another pitfall: if Antigravity's workspace is set to your home directory, it also scans `~/.agents/skills/` (the shared Codex/DSH skill library with dozens of skills), billing every turn for them. Point the workspace to an actual project directory instead.

---

## License

MIT.
