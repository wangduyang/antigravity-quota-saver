# Antigravity 省额度 Skill · Google Antigravity Quota Saver

> **给 [Google Antigravity](https://antigravity.google) 用的省额度技能（Skill）**：用 L1/L2/L3 三档约束工具调用次数、上下文读法与回复长度，同样的工程任务最多能帮你省下近一半额度。
>
> Antigravity 实测：完成同一工程任务，**综合等效额度 -45%，工具调用 -67%，模型轮次 -57%，耗时 -60%**，且任务完成度 100%（单测全过）。

一句话原理：**额度大头是「对话历史长度 × 轮次」**——每一轮都要把全部历史重新作为输入发送。省额度的关键就是**少轮次、少读、短输出、保护缓存**。

[English] A quota-saving skill for Google Antigravity. Tiered L1/L2/L3 budgets for tool calls, context reading and reply length — cut your AI quota by up to ~45% on real engineering tasks.

[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Google%20Antigravity-blue)](https://antigravity.google)
[![Quota](https://img.shields.io/badge/quota-%2D45%25-brightgreen)]()
[![Tool calls](https://img.shields.io/badge/tool%20calls-%2D67%25-brightgreen)]()
[![Turns](https://img.shields.io/badge/turns-%2D57%25-brightgreen)]()

---

## 这是什么 / What is this

Google Antigravity 的额度是按 **token** 计费的，而且**上下文管理机制是「有自动压缩、没官方手动命令」**（详见下文「上下文管理现状」）。这个仓库提供一个可直接安装到 Antigravity 的 **Skill**（技能），通过一套行为约束，让 agent 在完成任务的同时把 token 消耗压到最低。

关键词：`Antigravity` `Google Antigravity` `省额度` `省 token` `quota saver` `skill` `AI agent 省成本` `L1 L2 L3` `prompt cache`

---

## 效果（Antigravity 实测）

测试任务：在已有 5 文件 C++17 工程上做 5 项功能扩展（`safe_div` / `mod` / `ipow` / `average` / `history` + CLI 参数 + 断言 ≥20 条），MSVC `cl` 编译并跑通单测。**三组都 100% 通过单测**，下面是同等完成度下的公平对比。

| 指标 | 无技能（原始账单） | 无技能（公平修正） | **v3.1.0 · L1** | 真实节省（公平口径） |
|---|---|---|---|---|
| 完成状态 | 100% 通过单测 | 100% 通过单测 | **100% 通过单测** | — |
| 模型轮次 | 14 轮 | 14 轮 | **6 轮** | **-57.1%** |
| 工具调用次数 | 24 次 | 24 次 | **8 次** | **-66.7%** |
| 未缓存输入 tokens | 98,624 | 61,824 | **39,492** | -36.1% |
| 缓存读取 tokens | 360,577 | 397,377 | **132,825** | **-66.6%** |
| 输出 tokens（5× 单价） | 14,309 | 14,309 | **8,476** | -40.8% |
| 总计原始 tokens | 473,510 | 473,510 | **180,793** | **-61.8%** |
| **综合等效计费额度** | 206,227 | 173,107 | **95,155** | **-45.0%** |

### 两种对照口径

- **原始账单（206,227）**：直接照抄 API 返回的 `uncached=98,624 / cached=360,577`。
- **公平修正（173,107）**：把 36,800 tokens 从未缓存挪回缓存读取（总量 473,510 不变）。原因是长会话里同一段前缀会被反复发送，实际命中率高于日志首轮统计值；不修正会**高估**无技能组的成本、也高估技能的收益。**README 采用公平口径作为对外数字。**

### 怎么读

- **轮次是最大杠杆**：14 轮 → 6 轮（-57%），而每轮都要重发全部历史，所以这一项直接压住了缓存读取（-66.6%）。
- **工具调用 -66.7%**：8 次正好卡在 L1 的「≤8 次」预算上，说明档位参数是有效的约束，不是摆设。
- **输出 -40.8%**：来自「精简输出」规则。
- **总量 -61.8%，折钱 -45%**：差额来自未缓存 token 与输出 token 的单价更高。
- **质量没有让步**：三组都是 100% 通过单测。

---


## 复现实验：四档 A/B 对照（Baseline / L1 / L2 / L3）

> 2026-12 补充的独立验证。用**同一模型、同一个 `research` 子代理、同一个任务**，只切换档位，直接比对运行日志。

**模拟任务**：分析 `_build_docx.py`、`_coverage_docx.py`、`_verify_docx.py` 三个脚本的职责、相互关系与核心构建/校验逻辑（**3 个脚本合计仅约 600 行**）。

### 一、Token / 额度节省（基于日志实测）

| 档位 | 推理轮次（PLANNER） | 工具步骤（GENERIC） | 紧凑日志 `transcript.jsonl` | 完整日志 `transcript_full.jsonl` | 相对 Baseline |
|---|---|---|---|---|---|
| **Baseline** | 7 轮 | 9 步 | 25,651 B | 48,446 B | 基准 |
| **L1 日常** | 5 轮（-28.6%） | 6 步（-33.3%） | 17,578 B（-31.5%） | 38,186 B（-21.2%） | **约省 25%–30%** |
| **L2 中等** | 5 轮（-28.6%） | 6 步（-33.3%） | 17,249 B（-32.8%） | 36,352 B（-25.0%） | **约省 30%–35%** |
| **L3 极限** | 5 轮（-28.6%） | 6 步（-33.3%） | 17,265 B（-32.7%） | 32,065 B（-33.8%） | **约省 35%–40%** |

> **关键发现**：3 个脚本本身只有约 600 行，**并行读取的物理下限就是 5 轮 / 6 步**，所以 L1/L2/L3 在工具调用次数上拉不开差距。
> 真正的差距全部体现在**输出长度压缩**上——`full_bytes` 从 -21.2% 一路降到 -33.8%。由于输出 token 单价约为输入的 5 倍，**实际费用降幅比字节降幅更大**。

### 二、效果与质量对比

| 档位 | 核心结论准确率 | 保留的内容 | 舍弃的内容 | 实际可用性 |
|---|---|---|---|---|
| **Baseline** | 100% | 全部逻辑 + 行号区间 + ASCII 架构图 + XML 标签名 + 冗余变量提示 | 无 | 适合正式文档 / 逐行审计 |
| **L1 日常** | **100%** | 流水线关系、路径、字体/行内/缩进/分页逻辑、`w:t` 原理、`keys` 风险、下一步建议 | 行号展开、ASCII 图、部分 XML 细节 | **几乎无损，日常开发最稳** |
| **L2 中等** | **100%** | 同 L1，但合并了次要条目、字数更紧凑（并补充了 `sys.argv` 参数化建议） | 更细的边界条件描述 | **基本无损，性价比最高** |
| **L3 极限** | ~95% | 三脚本职责、相互关系、核心机制与文件路径 | 行内正则细节、此致状态机、冗余提示与下一步建议 | 只够快速看懂/定位，**不适合改代码前做细查** |

> L3 的诚实说明：本次实际输出约 **750 字**，并未严格卡到 ≤400 字——说明"极限档"的约束是**软约束**，模型会为了保住结论而适当超字数。

### 三、选档建议

| 你想干什么 | 用哪档 | 预期节省 |
|---|---|---|
| 日常写代码 / 排错 | **L1（默认）** | 约省 **25%–30%**，信息基本无损 |
| 想省额度但还要改代码 | **L2** | 约省 **30%–35%**，核心机制都在 |
| 只问「是什么 / 在哪 / 能不能用」 | **L3（喊「极限」）** | 约省 **35%–40%**；大仓库下配合「只读局部」能到 **50%–70%** |

### 四、真实体感：四轮对话只吃掉 1% 的 5 小时额度

这轮四组实验本身跑了 **4 轮对话**（含 Baseline / L1 / L2 / L3 各组各 2 个 `research` 子代理），结束时 Antigravity 用量面板显示：

| 分组 | 周额度 | 5 小时限额 |
|---|---|---|
| **Gemini 模型** | 剩余 64%（4 天 21 小时后重置） | **剩余 99%**（4 小时 34 分后重置） |
| Claude 和 GPT 模型 | 剩余 100% | 剩余 100% |

也就是说：**整场四档 A/B 实验只花掉约 1% 的 5 小时额度**——从"体感"侧印证了日志差异：轮次和输出压住之后，额度消耗是肉眼可见地低。

### 五、什么时候不该用省额模式

一句话：**日常定位问题、理解代码、做技术决策，L1/L2 基本等价于常规模式**；只有当你要**逐行审计、穷举所有细节、或直接生成长篇文档**时，才应该退出省额模式。

---
## 快速开始

```bash
git clone https://github.com/wangduyang/antigravity-quota-saver.git
cd antigravity-quota-saver
mkdir -p ~/.gemini/config/skills/antigravity-quota-saver
cp quota-saver/SKILL.md ~/.gemini/config/skills/antigravity-quota-saver/SKILL.md
```

> Windows 路径：`C:\Users\<你>\.gemini\config\skills\antigravity-quota-saver\SKILL.md`
> 目录名要与 frontmatter 里的 `name` 保持一致。

英文版（纯 ASCII，内容等价）：`quota-saver/SKILL.en.md`。

### 启用

**必须新建对话**（技能在会话启动时注入上下文），然后说：

| 你说 | 效果 |
|---|---|
| `/antigravity-quota-saver` 或「省额度模式」 | **L1 日常**（工具 ≤8，回复 ≤1200 字） |
| 「中等省额度」 | L2（工具 ≤6，回复 ≤800 字） |
| 「极限省额度」 | L3（工具 ≤3，回复 ≤400 字，只给结论与路径） |
| 「可以详细点」 | 回 L1 |

### 验证是否生效

看这三条行为：

1. 调研主动交给 `research` 子代理
2. 读文件用 `grep` / `head` 而不是整篇读
3. 检索类任务结尾给出「检索入口」

✅ 也可以直接在 `/` 斜杠列表里看到并调用本技能（实测自定义技能会出现在该列表中）。

---

## 技能做了什么

| 规则 | 省什么 |
|---|---|
| 调研 / 读大文件 / 扫目录交给子代理 | 主上下文 |
| 同一轮并行发出独立读取 | 轮次 |
| 大文件用 `grep` / `head` / `tail`，日志重定向 | 主上下文 |
| 同一文件只读一次 | 主上下文 |
| 会话中途不装卸 MCP、不增删技能 | **缓存**（避免打穿 prompt 前缀） |
| 单任务 5–8 万 token，完成即建议开新会话 | 历史累积 |
| 不 @ 整个目录 | 上下文 |
| 精简输出 | 输出（单价约为输入 5 倍） |

**质量保底**：检索类任务结尾必须给「检索入口」（关键词/数据源/筛选条件），让用户能自行深挖——深度以「可操作性」形式保留，而不是塞进回复里。

---

## 为什么额度消耗这么快

### 上下文管理现状

Antigravity 的上下文管理现状（截至 2026 年 12 月）：

| 能力 | 现状 |
|---|---|
| **自动压缩** | 有，且**不可关闭、不可配置阈值**（社区对"压缩得太早、把关键约束压没了"抱怨很多） |
| **官方 `/compact`** | **没有**。官方 CLI 文档 29 条斜杠命令里没有它，论坛至今仍在提这个需求 |
| **社区插件版 `/compact`** | **有**。通过调用内部压缩 hook + 打开 `enable-compact-slash-command` 实验开关实现（如 `bettergravity` 的 compact 插件） |
| 官方相关命令 | `/context`（上下文用量面板）、`/fork`、`/rewind`、`/clear` |

所以：**如果你装了 compact 插件，`/compact` 是能用的**；没装就只能靠「约束 agent 行为 + 开新会话」。

最容易忽视的一点：**会话中途装卸 MCP 工具会让 prompt 前缀变化，缓存全部失效**，之后每轮都按全价计费——这比「回复太长」贵得多。

---

## 版本历史

| 版本 | 变化 |
|---|---|
| v1 | 初版，单一模式 |
| v2 | 分档（L1/L2/L3）+ 质量保底 + 检索入口 |
| v2.1 | 加入并行读取与 shell 串联 |
| v2.2 | 修 PowerShell 5.1 语法，加适用范围提示 |
| v3.0 | 精简为最短 6 条规则 |
| **v3.1** | **回到 8 条规则 + 修正 `&&` 语法**（本次实测版本） |

---

## 高级：DLP 环境下的坑

如果机器装有企业 DLP 加密代理（如 `EstEncrpyDlp`），外部进程写入的技能文件会被加密，Antigravity 读到密文，表现为：

| 现象 | 真因 |
|---|---|
| `invalid frontmatter format` | 读到密文 |
| `read_file` 报 `binary file (application/octet-stream)` | 同上 |
| 日志 `skills.go:313 Failed to parse skill file` | 同上 |
| 但 PowerShell 读文件正常 | PowerShell 在 DLP 白名单里 |

**解法：让 Antigravity 自己写这个文件。** 在对话里说：

```
用 PowerShell 按 UTF-8 读取 quota-saver/SKILL.md 全文，
再用你的写文件工具写入 ~/.gemini/config/skills/antigravity-quota-saver/SKILL.md，
UTF-8 无 BOM，写完用 read_file 读回确认是文本而非 binary。
```

另一个坑：如果 Antigravity 的工作区设成用户主目录，它会额外扫描 `~/.agents/skills/`（Codex/DSH 的共用技能库，几十个），每轮都计费。想让 Antigravity 只用本项目技能，就把工作区指向真实项目目录。

---

## 让更多人看到 / Discoverability

- 给本仓库加 **Topics**：`antigravity`、`google-antigravity`、`quota`、`skill`、`ai-cost`、`prompt-engineering`、`llm`（GitHub 仓库页 → 右侧齿轮 → Topics）
- 给 repo 描述加上关键词：`Google Antigravity 省额度技能（Skill）：L1/L2/L3 分档，工具调用与输出预算，实测 -45% 额度`
- 在 Antigravity 相关社区（Reddit r/google_antigravity、V2EX、开发者论坛）分享实测表格——数字本身就是最好的传播点

---

## 许可

MIT。