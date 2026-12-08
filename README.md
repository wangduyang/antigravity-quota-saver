# Antigravity 省额度技能 · 部署与维护手册

> 适用于：Google Antigravity App（本机为 2.38.0 / Windows 11 / Google AI Pro）
> 关键前提：这台机器装有 DLP 加密代理（`EstFlmonDlp` / `EstEncrpyDlp`），它会**破坏外部进程写入的技能文件**。
> 这份文档记录两次踩坑后的最终可用方案。

---

## 1. 目录结构

```
D:\antigravity-skills\
├── README.md                 ← 本文件
└── quota-saver\
    ├── SKILL.md              ← v2 母本（改版本改这里）
    ├── SKILL.md.v1           ← v1 备份
    └── SKILL.en.md           ← 纯 ASCII 英文版（备用，见 §6）

C:\Users\Administrator\.gemini\config\skills\
├── antigravity-saver\        ← 实际生效的技能（必须由 Antigravity 自己写）
│   └── SKILL.md
└── cua-driver\               ← 系统自带（junction）
```

**D 盘是母本，C 盘是副本。** 母本可读可改，但不能直接生效；副本生效，但不能由外部工具改。

---

## 2. 核心限制：DLP 加密

### 现象

| 你看到 | 实际原因 |
|---|---|
| 技能报 `invalid frontmatter format` | 文件被加密，Antigravity 读到密文，YAML 解析失败 |
| `read_file` 报 `appears to be a binary file (application/octet-stream)` | 同上，密文对文本检测器就是二进制 |
| 日志 `skills.go:313 Failed to parse skill file` | 同上 |
| 文件用 PowerShell 读一切正常 | PowerShell 在 DLP 白名单里，能拿到明文 |

### 已排除的原因（别再走弯路）

- ❌ frontmatter 格式错误（最小 ASCII 版同样失败）
- ❌ BOM（字节级验证：`2D 2D 2D`，无 BOM）
- ❌ 换行符（LF/CRLF 都一样）
- ❌ 中文/全角符号（纯英文版同样失败）
- ❌ 文件权限/ADS（属性只有 `Archive`，无额外数据流）
- ❌ junction 不被支持（`cua-driver` 就是 junction，能正常工作）

### 结论

**文件由谁写入，决定 Antigravity 能否读取。**

- 外部工具（PowerShell / 脚本 / 编辑器）写入 → 被加密 → **读不了**
- Antigravity 自己写入 → 正常 → **能读**

---

## 3. 正确工作流（改版本时照做）

### 步骤 1：改母本

编辑 `D:\antigravity-skills\quota-saver\SKILL.md`（任意编辑器均可）。

### 步骤 2：让 Antigravity 抄到它自己的目录

在 Antigravity 对话里发：

```
请执行文件同步：
1. 用 PowerShell 读取 D:\antigravity-skills\quota-saver\SKILL.md 全文
   （直接 read_file 会误判为二进制，必须用 PowerShell 按 UTF-8 读）
2. 覆盖写入 C:\Users\Administrator\.gemini\config\skills\antigravity-saver\SKILL.md
3. frontmatter 的 name 必须是 antigravity-saver，description 沿用现有的多行 >- 写法
4. UTF-8，不要 BOM
5. 写完用 read_file 读回前 15 行，确认能正常读出文本（非 binary）
```

### 步骤 3：开新对话

**技能在会话启动时注入上下文**，现有对话不会热更新。必须 **新建对话**，然后说：

- `/antigravity-saver` 或「省额度模式」→ L1
- 「极限省额度」→ L3

---

## 4. 档位定义

| 档位 | 触发 | 工具调用 | 回复长度 |
|---|---|---|---|
| **L1 日常** | 默认 | ≤ 8 次 | ≤ 1200 字 |
| **L2 中等** | 说「中等省额度」 | ≤ 6 次 | ≤ 800 字 |
| **L3 极限** | 说「极限」 | ≤ 3 次 | ≤ 400 字，只给结论与路径 |

核心规则：调研交给 `research` 子代理、大文件用 `grep`/`head`、同一文件只读一次、会话中途不动 MCP/技能、单任务 5–8 万 token。

**质量保底（不可省）**：检索类任务结尾必须给「检索入口」（关键词/数据库/筛选条件），让用户自行深挖。这是 v2 相对 v1 最关键的改进。

---

## 5. 排错手册

| 症状 | 先查什么 | 处理 |
|---|---|---|
| 技能列表里没有 | `/` 斜杠列表**只显示内置技能**，不能作为判断依据 | 看设置→自定义面板的技能计数，或让 agent 读文件确认 |
| 报 invalid frontmatter | 文件是不是外部工具写的 | 按 §3 让 Antigravity 重写 |
| read_file 说 binary | 同上 | 同上；或改用 PowerShell 读内容判断 |
| 有两个同名技能 | `Get-ChildItem C:\Users\Administrator\.gemini\config\skills` | 删掉多余的目录（junction 用 `cmd /c rmdir`） |
| 改了文件但行为没变 | 是不是在旧对话里测的 | 开新对话 |
| 日志确认 | `%APPDATA%\Antigravity\logs\language_server.log`，搜 `skills.go` | 有 `E....` 行就是解析失败；0 条 ERROR 是正常 |

---

## 6. 备用方案（DLP 连 Antigravity 写入也拦时）

用纯 ASCII 英文版 `SKILL.en.md` 做对照：
- 若英文版能被加载而中文版不能 → 是内容编码触发的问题，改用英文版
- 若两者都不能 → DLP 拦截范围更大，考虑把技能放到项目级 `.agents\skills\`（需项目根不是用户主目录）

---

## 7. Antigravity 技能路径规则（官方）

| 层级 | 路径 | 说明 |
|---|---|---|
| 工作区级 | `<项目根>\.agents\skills\<名字>\SKILL.md` | 项目内共享，可提交到版本库 |
| 全局 | `%USERPROFILE%\.gemini\config\skills\<名字>\SKILL.md` | 所有工作区可用 |
| 插件提供 | `%USERPROFILE%\.gemini\config\plugins\*\skills\` | 插件自带，如 `cua-driver` |

⚠️ **注意**：如果 Antigravity 的工作区被设成用户主目录（`C:\Users\Administrator`），它会额外读取 `<主目录>\.agents\skills\`——那是 **Codex / DSH 共用的技能库（约 54 个）**，每轮都会计入 token。想让 Antigravity 只用自己的技能，就必须让工作区指向真实项目目录，而不是主目录。

---

## 8. 参考数据（A/B 实测）

测试任务：CVPR 2026 医学论文检索，对比普通模式与 saver L1。

| 指标 | 普通模式 | saver L1 | 节省 |
|---|---|---|---|
| 工具调用 | 10 次 | 4 次 | -60%（检索类 -71.4%） |
| 上下文日志（compact） | 32.11 KB | 15.99 KB | -50.2% |
| 上下文日志（full） | 45.88 KB | 22.14 KB | -51.7% |
| 回复字数 | 6,511 字符 | 2,246 字符 | -65.5% |
| 检索入口 | 全项 | 全项 | **可用性无损** |

**v1 → v2 的变化**：v1 会丢掉细分领域（14 篇 vs 30 篇）；v2 改为保留完整「检索入口」，只压缩罗列条数，深度交给用户自行深挖。

---

## 9. 额度消耗的真实大头（结论）

一次 18 分钟任务的日志实测：

- 模型请求 15 次，累计 prompt token **343 万**
- 其中未命中缓存、全价计费 **217 万**
- 输出仅 6,952 token
- 上下文规模 21.5 万 → 24.1 万

**额度消耗 = 对话历史长度 × 轮次**，跟模型选择、技能数量关系不大（技能约占 3.4%）。

**最有效的省额度手段，按性价比排序：**

1. 控制会话长度（5–8 万 token 内完成一个任务，做完就开新会话）
2. 别在会话中途装卸 MCP——工具定义变化会**打穿 prompt 缓存**，之后每轮全价
3. 降低思考档位（High → Medium）
4. 用 research 子代理吸收上下文
5. 精简输出（输出单价约为输入的 5 倍）

---

*最后更新：2026-12-08 · 版本：技能 v2*