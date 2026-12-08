# antigravity-quota-saver

> 给 **Google Antigravity** 用的「省额度技能」：用分档规则压住工具调用、上下文体积和输出长度，
> 在实测任务中把 **token 消耗降低 55%–65%**，同时保留检索入口不丢深度。

一句话原理：**Antigravity 的额度大头是「对话历史长度 × 轮次」**——每轮都要把全部历史重新作为输入发送。
所以省额度的关键不是换模型，而是**少轮次、少读、短输出**。

---

## 效果（实测）

同一任务（CVPR 2026 医学论文检索）对比普通模式与本技能的 L1 档：

| 指标 | 普通模式 | L1 日常 | 节省 |
|---|---|---|---|
| 工具调用 | 10 次 | 4 次 | **-60%**（检索类 -71.4%） |
| 上下文日志（compact） | 32.11 KB | 15.99 KB | -50.2% |
| 上下文日志（full） | 45.88 KB | 22.14 KB | -51.7% |
| 回复字数 | 6,511 | 2,246 | **-65.5%** |
| 检索入口完整性 | 全项 | 全项 | **可用性无损** |

另一个模拟场景（C++ 工程 5 文件 + 编译验证）：综合费用下降 **55%–62%**。

---

## 快速开始

### 安装

Antigravity 的技能就是一个带 YAML frontmatter 的 `SKILL.md`。放到全局技能目录即可：

```bash
# 克隆
git clone https://github.com/wangduyang/antigravity-quota-saver.git
cd antigravity-quota-saver

# 建目录（目录名要与 frontmatter 里的 name 一致）
mkdir -p ~/.gemini/config/skills/antigravity-quota-saver

# 放入技能文件
cp quota-saver/SKILL.md ~/.gemini/config/skills/antigravity-quota-saver/SKILL.md
```

> Windows 路径：`C:\Users\<你>\.gemini\config\skills\antigravity-quota-saver\SKILL.md`

**如果你不想让其他人看到中文**，用纯 ASCII 英文版 `quota-saver/SKILL.en.md`（内容等价）。

### 启用

**必须新建对话**（技能在会话启动时注入上下文，现有对话不会热更新），然后说：

| 你说 | 效果 |
|---|---|
| `/antigravity-quota-saver` 或「省额度模式」 | **L1 日常**（工具 ≤8，回复 ≤1200 字） |
| 「中等省额度」 | **L2**（工具 ≤6，回复 ≤800 字） |
| 「极限省额度」 | **L3**（工具 ≤3，回复 ≤400 字，只给结论与路径） |
| 「可以详细点」或「退出省额度」 | 回 L1 或退出 |

### 验证是否生效

看它是否开始遵守这三条，就是生效了：

1. 调研主动交给 `research` 子代理
2. 读文件用 `grep`/`head` 而不是整篇读
3. 检索类任务结尾给出「检索入口」

⚠️ **不要用 `/` 斜杠列表判断**——那个列表**只显示内置技能**，自定义技能从来不在里面。

---

## 技能做了什么

| 规则 | 省什么 |
|---|---|
| 调研/读大文件交给 `research` 子代理，只回报结论+路径 | 主上下文 |
| 大文件用 `grep`/`head`/`tail`，禁止整篇 `cat` | 主上下文 |
| 同一文件只读一次 | 主上下文 |
| 会话中途不装卸 MCP、不增删技能 | **缓存**（避免打穿 prompt 前缀） |
| 单任务 5–8 万 token，做完建议开新对话 | 历史累积 |
| 日常用 Medium 档，High/Carbon 只用于难题 | 单价 |
| 不 @ 整个目录 | 上下文 |
| 精简输出 | 输出（单价约为输入 5 倍） |

**质量保底**：检索类任务结尾必须给「检索入口」（关键词/数据库/筛选条件），让用户能自行深挖——
这是它的设计核心：**深度以「可操作性」形式保留，而不是塞在回复里**。

---

## 为什么需要专门做一个技能

Antigravity 的内置能力 | 现状
---|---
自动截断旧对话 | 有，但到上限才介入，且不可控
手动 `/compact` | **没有**
`research` 子代理 | 有，但需要提示才会用

所以「省额度」只能靠**约束 agent 的行为习惯**，这正是 skill 能做的事。

---

## 高级：DLP 环境下的坑（重要）

如果你的机器装有**企业 DLP 加密代理**（如 `EstEncrpyDlp`），会把外部进程写入的文件加密，
导致 Antigravity 读到密文，表现为：

| 现象 | 真因 |
|---|---|
| `invalid frontmatter format` | 读到密文 |
| `read_file` 报 `binary file (application/octet-stream)` | 同上 |
| 日志 `skills.go:313 Failed to parse skill file` | 同上 |
| 但用 PowerShell 读文件一切正常 | PowerShell 在 DLP 白名单里 |

**已验证的排除项**：不是 frontmatter 格式、不是 BOM、不是换行符、不是中文、不是权限、
也不是 junction 不支持（`cua-driver` 就是 junction，能正常工作）。

**解法：让 Antigravity 自己写这个文件。** 在对话里说：

```
请读取 quota-saver/SKILL.md 的内容，用 PowerShell 按 UTF-8 读，
然后覆盖写入 ~/.gemini/config/skills/antigravity-quota-saver/SKILL.md，
保持 UTF-8 无 BOM，写完用 read_file 读回确认是文本而非 binary。
```

**另一个坑**：如果 Antigravity 的工作区被设成用户主目录（`C:\Users\<你>`），
它会额外读取 `<主目录>\.agents\skills\`——那是 **Codex / DSH 共用的技能库**，
动辄几十个技能、每轮都计费。想让它只用自己的技能，**把工作区指向真实项目目录**。

---

## 仓库结构

```
antigravity-quota-saver/
├── README.md              ← 本文件
└── quota-saver/
    ├── SKILL.md           ← 技能正文（L1/L2/L3，v2）
    ├── SKILL.md.v1        ← v1 历史版本（无分档）
    └── SKILL.en.md        ← 纯 ASCII 英文版
```

---

## 额度消耗的真实数据

一次 18 分钟任务的日志实测：

- 模型请求 15 次，累计 prompt token **343 万**
- 其中未命中缓存、全价计费 **217 万**
- 输出仅 6,952 token
- 上下文规模 21.5 万 → 24.1 万

**技能本身只占约 3.4%。** 所以省额度的优先级是：

1. 控制会话长度（最有效）
2. 别在会话中途装卸 MCP（会打穿缓存）
3. 降低思考档位
4. 用子代理吸收上下文
5. 精简输出

---

## 许可

MIT。技能文本可自由修改和再分发。
实测数据来自个人环境，你的机器上效果可能不同，欢迎提 Issue 反馈。

---

*版本 v2 · 最后更新 2026-12-08*