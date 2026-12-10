# Antigravity 省额度 Skill · Google Antigravity Quota Saver

> **给 [Google Antigravity](https://antigravity.google) 用的省额度技能（Skill `v3.2.0`）**：按 **L1 / L2 / L3 工具轮次**分档，配合**同轮并行原生编辑**与**思考 + 输出双控**，在保证代码与单测 100% 无损通过的前提下，大幅压降上下文重刷轮次与高价输出 Token。
>
> C++17 工程最新四档 A/B 实测（`v3.2.0`）：**总吞吐 Token 直降 43.9%–51.6%、工具步骤减少 40.7%–59.3%、模型轮次减少 43.8%–50.0%、综合等效计费额度节省 26.0%–30.7%**；同时相比 `v3.1.0` 将 L2/L3 的 **5× 高价思考+输出 Token 砍掉 51.6%–65.1%**，四档单测通过率均 **100%**。

一句话原理：**额度大头是「对话历史长度 × 轮次 + 5× 高单价思考与输出」**——每一轮都会重刷全部上下文历史，而内部 `thinking` 与可见回复均按高单价计费。省额度的关键就是**少轮次、同轮并行、短思考、短输出、保护缓存**。

[English] A quota-saving skill (`v3.2.0`) for Google Antigravity. Turn-based L1/L2/L3 budgets, same-turn parallel native edits, and dual thinking/output control — cutting total token throughput by ~44%–52%, tool steps by ~41%–59%, and weighted quota cost by ~26%–31% on real C++17 engineering + unit-test builds with 100% test pass rate.

[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Version](https://img.shields.io/badge/version-v3.2.0-orange)](quota-saver/SKILL.md)
[![Platform](https://img.shields.io/badge/platform-Google%20Antigravity-blue)](https://antigravity.google)
[![Quota](https://img.shields.io/badge/quota-%2D31%25-brightgreen)]()
[![Tool steps](https://img.shields.io/badge/tool%20steps-%2D59%25-brightgreen)]()
[![Turns](https://img.shields.io/badge/turns-%2D50%25-brightgreen)]()
[![Tokens](https://img.shields.io/badge/tokens-%2D52%25-brightgreen)]()

---

## 这是什么 / What is this

Google Antigravity 的额度按 **token** 计费，且**上下文管理机制是「有自动压缩、没官方手动命令」**（详见下文「上下文管理现状」）。这个仓库提供一个可直接安装到 Antigravity 的 **Skill**（技能），通过一套经实测迭代的行为约束，让 agent 在 100% 完成工程任务的同时把 token 与计费额度压到最低。

关键词：`Antigravity` `Google Antigravity` `省额度` `省 token` `quota saver` `skill` `AI agent 省成本` `L1 L2 L3` `prompt cache`

---

## 最新实测对比（C++17 工程开发 + 单测编译 · 四档对照）

**实验设置**：
- **测试任务**：在已有 8 文件 C++17 / CMake 工程（`StudentGradeManager`）中，为 `GradeBook` 新增 `std::optional<double> courseMedian(const std::string& course) const`（计算指定课程成绩中位数，偶数人数取中间两数均值，无人选修返回 `std::nullopt`），补充覆盖奇数人数、偶数人数、无人选修三种场景的单元测试，完成 MSVC `/W4` 零警告编译并通过 `ctest`。
- **控制变量**：同一模型（`Gemini 4 Carbon Medium`）、逐字节一致的独立工程目录、双盲独立子代理并发执行。**四档全部 100% 编译零警告并通过单测（`All tests passed.`）**。

### 一、Token / 额度节省对比（`v3.2.0` 日志实测）

| 档位 | 推理轮次（`PLANNER`） | 工具步骤（`GENERIC`） | 紧凑日志 `transcript.jsonl` | 完整日志 `transcript_full.jsonl` | 总吞吐 Token（`in+cache+out`） | 相对 Baseline（等效额度） |
|---|---|---|---|---|---|---|
| **Baseline（不省额）** | 16 轮 | 27 步 | 68,396 B | 69,195 B | 506,684 | 基准 |
| **L1 日常（≤6 工具轮）** | 8 轮（-50.0%） | 16 步（-40.7%） | 43,869 B（-35.9%） | 49,740 B（-28.1%） | **245,233（-51.6%）** | **省 26.5%** |
| **L2 中等（≤4 工具轮）** | 9 轮（-43.8%） | **11 步（-59.3%）** | **36,482 B（-46.7%）** | **42,215 B（-39.0%）** | 275,921（-45.5%） | **省 30.7%***（原始 -18.6%） |
| **L3 极限（≤3 工具轮）** | 9 轮（-43.8%） | 14 步（-48.1%） | 46,116 B（-32.6%） | 45,228 B（-34.6%） | 284,039（-43.9%） | **省 26.0%***（原始 -5.2%） |

### 二、精确 Token 账单与 `v3.1 → v3.2` 优化验证

等效计费权重：**`未缓存输入 × 1 + 缓存读取 × 0.1 + 输出（含思考）× 5`**

| 档位 | 未缓存输入 | 缓存读取 | **5× 输出（含思考）** | 等效额度（公平口径*） | 等效额度（原始账单） | `v3.1.0` 优化前对照 |
|---|---|---|---|---|---|---|
| **Baseline** | 65,901 | 434,398 | 6,385 | **141,266** | 141,266 | 141,266（基准） |
| **v3.2.0 L1 日常** | 47,230（-28.3%） | **190,484（-56.1%）** | 7,519（较 v3.1 **-18.3%**） | **103,873（-26.5%）** | 103,873（-26.5%） | 101,576（`out=9,203`） |
| **v3.2.0 L2 中等** | 64,549* | 205,383（-52.7%） | **5,989（较 v3.1 -65.1%）** ⭐ | **97,932（-30.7%）** ⭐ | **115,032（-18.6%）** | 153,968（**+9.0% 反噬**，`out=17,176`） |
| **v3.2.0 L3 极限** | 80,111* | 197,109（-54.6%） | **6,819（较 v3.1 -51.6%）** | **104,487（-26.0%）** | 133,917（-5.2%） | 124,121（-12.1%，`out=14,103`） |

> *注：公平口径仅还原并发压测时 L2 第 3 步（约 19k tokens）、L3 第 20 步（约 32.7k tokens）各遭遇的 1 次后端冷节点 `cache_read_tokens=0` 偏差（按正常 `0.1×` 缓存命中折算）。即便按未还原的原始账单，**`v3.2.0` L2 的等效额度也从 `v3.1.0` 的 `153,968` 直降 `25.3%` 至 `115,032`**，彻底消除了超支反噬。

**关键技术发现（为什么 `v3.2.0` 改为「按轮次限额 + 双控思考与输出」）**：
1. **`v3.1.0`「死卡工具总次数」引发的跷跷板反噬**：在 C++ 写代码 + 编译任务中，`v3.1.0` 卡死「工具 ≤6 / ≤3 次」，逼得模型在 L2/L3 放弃原生 `edit_file`（改 3 个文件要占 3 次工具），把「重写 3 个源文件 + CMake + CTest」塞进单条 PowerShell 脚本盲跑，并在 `thinking` 阶段狂烧 **14,103–17,176 个 5× 高价思考 Token** 做脑内预演，导致 L2 反超 Baseline **+9.0%**。
2. **`v3.2.0` 的破局验证**：改为**按工具轮次限额**（同轮并行 3 次 `edit_file` 只计 1 轮）并加入**内部思考不默写代码草稿**约束后，L2 的高价 `output_tokens` 从 **`17,176` 暴跌 65.1% 至 `5,989`（甚至比不省额 Baseline 的 `6,385` 更低）**，L3 从 **`14,103` 腰斩至 `6,819`（-51.6%）**。
3. **顺带固化环境首探规则**：本轮日志显示，三组子代理在 Windows 默认 `PATH` 无 `cmake` 时各多花了 1–2 轮定位 VS 编译链；`v3.2.0` 现已将**「首次列目录时顺带 `Get-Command` 确认编译器路径」**固化入规则 5，日常构建可再稳省 1–2 轮（额外再降 ~15% 上下文重刷）。

### 三、效果与质量（准确率）对比

| 档位 | 核心功能与单测准确率 | 保留的内容 | 舍弃的内容 | 实际可用性 |
|---|---|---|---|---|
| **Baseline** | **100%**（MSVC `/W4` 零警告，`ctest` 全过，覆盖空/奇/偶） | 原生 `edit_file` 逐文件 Diff、精确行号链接（`#L31-L33` 等）、代码片段、完整用例数值与构建细节 | 无 | 适合需要精细 Code Review 与完整留档的开发 |
| **L1 日常** | **100%**（零警告，Ninja + MSVC 构建，`ctest` 全过） | **同轮并行原生 `edit_file`**（保留明文 UTF-8 与 IDE Diff）、3 个修改文件绝对路径、核心算法逻辑、奇/偶/空测试数据、验证结果与下一步动作 | 代码块复述、行号区间展开、冗余探测说明 | **完全无损且工程最稳**，日常 C++ / 多文件开发默认首选 |
| **L2 中等** | **100%**（零警告，额外多覆盖 1 人奇数与双组偶数共 6 组断言） | **同轮并行原生 `edit_file`**（彻底解决 `v3.1` 脚本覆写触发的 DLP 加密头问题）、文件绝对路径、单文件改动摘要、编译命令与测试结果 | 大段过程铺垫与代码摘录 | **代码与 Diff 完全无损，高价思考开销最低**，改代码追求性价比首选 |
| **L3 极限** | **100%**（零警告，CMake + MSVC 构建，`ctest` 全过） | **同轮并行原生 `edit_file`**、一句话通过结论、3 个修改文件绝对路径、一句话改动点与复测命令 | 算法细节展开、测试具体数值罗列 | **代码执行无损，汇报极简**；适合快速定位、小需求一把改完跑通 |

### 四、选档建议

| 你的场景 | 推荐档位 | 预期效果 |
|---|---|---|
| 日常多文件写代码 / 排错 / 构建验证 | **L1 日常（默认）** 或 **L2 中等** | 等效额度省 **~26%–31%**，总吞吐省 **~46%–52%**，保留原生 `edit_file` IDE Diff |
| 只问「是什么 / 在哪 / 能不能用」或极简小改 | **L3 极限（说「极限」）** | 纯只读 ≤2 轮、改码 ≤3 工具轮，回复精简至结论 + 路径 |
| 逐行安全审计、穷举细节、撰写长篇正式文档 | **退出省额模式（说「详尽」）** | 质量优先于额度 |

---

## 快速开始

```bash
git clone https://github.com/wangduyang/antigravity-quota-saver.git
cd antigravity-quota-saver
mkdir -p ~/.gemini/config/skills/antigravity-quota-saver
cp quota-saver/SKILL.md ~/.gemini/config/skills/antigravity-quota-saver/SKILL.md
```

> Windows 路径：`C:\Users\<你>\.gemini\config\skills\antigravity-quota-saver\SKILL.md`（或现有 `antigravity-saver\SKILL.md`）
> 目录名建议与 frontmatter 里的 `name` 保持一致。

英文版（纯 ASCII，内容等价）：`quota-saver/SKILL.en.md`。

### 启用

**新建对话**后说（也可直接在 `/` 斜杠菜单中选择 `/antigravity-quota-saver`）：

| 你说 | 效果 |
|---|---|
| `/antigravity-quota-saver` 或「省额度模式」 | **L1 日常**（工具轮次 ≤6 轮，回复 ≤1200 字） |
| 「中等」或「中等省额度」 | **L2 中等**（工具轮次 ≤4 轮，回复 ≤800 字） |
| 「极限」或「极限省额度」 | **L3 极限**（工具轮次 ≤3 轮 / 纯只读 ≤2 轮，回复 ≤400 字，只给结论与路径） |
| 「可以详细点」 / 「详尽」 | 回 L1 / 退出省额模式 |

### 验证是否生效

看这四条行为：

1. 大范围调研主动交给 `research` 子代理，小范围多文件同轮并行 `read_file`
2. 改代码走同轮并行原生 `edit_file`（不拿脚本拼字符串盲写源码）
3. 构建与单测用 `; if ($?)` 压进单条同步命令（`WaitMsBeforeAsync: 10000`）
4. 检索类任务结尾给出「检索入口」

---

## 技能做了什么（`v3.2.0`）

| 规则 | 省什么 |
|---|---|
| 调研 / 扫大目录交给 `research` 子代理 | 主线程上下文累积 |
| 同轮并行 `read_file` / 并行原生 `edit_file` | **轮次**（避免多轮重刷 2–4 万历史缓存）+ 保住 IDE Diff |
| 大文件按行号或 `Select-String` 局部读取 | 单轮输入体积 |
| 同一文件只读一次 | 重复输入开销 |
| 会话中途不装卸 MCP、不增删技能 | **Prompt 缓存命中率**（避免打穿前缀全价重算） |
| 首探顺带 `Get-Command` 查编译器 + 构建单测单命令同步等待（`10000ms`） | 报错重试轮次 + 后台异步唤醒额外轮次 |
| 单任务 5–8 万 token，完成即建议 New Conversation / `/compact` | 长会话滚雪球 |
| **双控内部 `thinking` 与可见回复** | **5× 高单价输出 Token**（消除脑内默写代码反噬） |

**质量保底**：检索类任务结尾必须给「检索入口」（关键词 / 数据源 / 筛选条件），让用户能自行深挖；工程任务必须保留结论、关键文件绝对路径与下一步动作。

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
| v3.1 | 回到 8 条规则 + 修正 `&&` 语法 |
| **v3.2** | **按工具轮次分档 + 强制同轮并行原生 `edit_file` + 双控 `thinking` 与回复 + 首探环境与 `10000ms` 同步构建**（消除写代码任务的思考膨胀反噬，L2 高价输出直降 65%） |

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
- 给 repo 描述加上关键词：`Google Antigravity 省额度技能（Skill v3.2）：按轮次分档 + 双控思考与输出，C++ 实测吞吐 Token -52%、等效额度 -31%`
- 在 Antigravity 相关社区（Reddit r/google_antigravity、V2EX、开发者论坛）分享实测表格——数字本身就是最好的传播点

---

## 许可

MIT。
