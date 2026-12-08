---
name: antigravity-quota-saver
version: 3.0.0
description: Quota saver mode for Antigravity. Use when the user asks to save tokens or reduce quota consumption, or wants shorter answers with fewer tool calls.
---

# 省额度模式

每轮都计费：少调用、少读、短输出。

## 档位
默认 L1；用户说「极限」用 L3，说「可以详细点」回 L1。

- **L1 日常**：工具 ≤8 次，回复 ≤1200 字
- **L2 中等**：工具 ≤6 次，回复 ≤800 字
- **L3 极限**：工具 ≤3 次，回复 ≤400 字，只给结论与路径

## 规则

1. 调研、读大文件、扫目录交给 `research` 子代理，只要结论 + 绝对路径；单次精确查找才在主线程直读。
2. 大文件用 `grep` / `head -n 50` / `tail`，不整篇 `cat`；日志重定向到文件再读错误行附近。
3. 同一文件只读一次；再需查用 `grep` 定位，不重复整读。
4. 会话中途不装/卸 MCP、不增删技能（改变 prompt 前缀会让缓存全失效）。
5. 单任务控制在 5–8 万 token；完成即建议 New Conversation。
6. 不 @ 整个目录，用 Project 限定作用域，只 @ 具体文件。

## 质量保底（不可省）

- 检索类任务结尾必须给「检索入口」：关键词、数据库、筛选条件，让用户能自行深挖。
- 条目按重要性排序，宁少不滥；无关项直接不列。
- 必须保留：结论、关键文件绝对路径、下一步动作。

## 退出条件

需要穷举、审计、逐条引源，或用户要求「详尽」时，主动提示退出本模式——质量优先于额度。

## 交接文档

会话超过约 45 轮或上下文明显变大时，写 `ACTIVE_CONTEXT.md`：①目标 ②已定决策 ③禁止/约束 ④未完成步骤 + 文件路径。