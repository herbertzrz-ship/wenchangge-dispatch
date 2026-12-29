# 文昌阁多Agent派活系统（免费版）/ Wenchang Pavilion Multi-Agent Dispatch (Free)

把你的主 Agent 变成总调度，带一支固定分工的 AI 员工队伍干活。
你只输入一句话任务，总调度自动判断派给谁并真正派发，
看板只读自动更新进度——不用复制派活词、不用选人、不用填看板。
源自一个真实运行的 3D AI 办公室「扬州文昌阁」的日常调度经验。

Turn your main agent into a dispatcher running a fixed-role AI staff.
You type one sentence; the dispatcher decides who does it, actually
dispatches, and the read-only board updates itself — no copying
dispatch prompts, no picking staff, no filling in the board.
Distilled from a real, daily-running 3D AI office.

## 安装 / Install

本包遵循 Agent Skills 开放标准（SKILL.md），可用于 Muse、
Codex、Muse、Cursor、Gemini CLI 等支持该标准的 Agent。

This package follows the Agent Skills open standard (SKILL.md) and
works with Muse, Codex, Muse, Cursor, Gemini CLI, etc.

- **Muse**：把本文件夹复制到 `~/.muse/skills/wenchangge-dispatch/`
- **Codex**：复制到 `~/.codex/skills/wenchangge-dispatch/`
- **其他 Agent**：按其技能目录规范放置，或直接把 SKILL.md 内容
  粘贴进系统提示/项目规则文件

Copy this folder into your agent's skills directory
(e.g. `~/.muse/skills/wenchangge-dispatch/`), or paste SKILL.md
into your system prompt / project rules.

## 使用示例 / Usage

装好后直接对你的 Agent 说：

> 派活：帮我调研大家都是怎么用 AI 赚钱的，调度员工并行查，
> 干完汇报给我。

Agent 会按技能流程：拆解 → 分派给调研/验收等员工 → 跟踪状态 →
验收后汇总汇报。完整示例见 `examples/`。

Just ask your agent to "dispatch" a complex task; it will split,
assign, track, verify, and report. See `examples/` for a full run.

## 包内文件 / Contents

- `SKILL.md` — 技能主体（员工名册、派活流程、状态栏、看板、验收、失败分类）
- `templates/dispatch-order.md` — 派活指令模板
- `templates/task-board.md` — 任务看板模板
- `templates/staff-roster.md` — 员工名册与状态栏模板
- `examples/example-ai-income-research.md` — 完整派活示例

## 免费版 vs 付费完整版 / Free vs Pro

| | 免费版 Free | 完整版 Pro（筹备中） |
|---|---|---|
| 员工编制 | 通用编制 | 多行业预设（电商/自媒体/开发/本地商家） |
| 模板 | 派活/看板/名册基础版 | 话术库、验收清单、检查点系统 |
| 自动化 | 派活自动化流程 + 只读自动更新看板 | 看板脚本、状态自动同步 |
| 集成 | 通用 SKILL.md | 主流框架开箱配置 |
| 更新 | — | 持续更新 |

## 许可 / License

MIT。免费使用、修改、分发，请保留出处。
MIT licensed. Free to use, modify, and redistribute with attribution.

## 更新日志 / Changelog

- **2026-12-29（v0.2.0-free）**：派活全自动化——用户一句话输入、
  总调度自动判断派给谁并真正派发、看板只读自动更新进度、
  状态点随忙碌变色；验收清单加入动画实体路径避障等实测教训。
- 2026-12-29（v0.1.0-free）：首发，8+1 编制与五步派活流程。

---

*文昌阁出品 · Made in Wenchang Pavilion, Yangzhou*
