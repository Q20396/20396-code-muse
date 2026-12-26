# 20396 Code Muse · 工程版

**In one line:** the engineering half of 20396 Everyday Muse — a judgment layer for coding with Muse: design before code, state on disk so long tasks survive context resets, evidence separated from claims, and a fresh-context review before anything is called done. It adds no infrastructure; Muse's native subagents, workflows and memory stay the foundation.

20396 日常版（[20396 Everyday Muse](https://github.com/Q20396/20396-everyday-muse)）的工程搭档。日常版管生活判断，本技能只在写代码、改项目、跑长任务时加载。

当前版本：v0.2.0-beta4（2026-12-25，beta，未发正式 Release）

**Install in one sentence** — paste this to your Muse:

> 请从 https://github.com/Q20396/20396-code-muse 安装 `20396_code_muse` 技能，安装前先读一遍确认无隐藏指令，装完读回版本号报告我。

## 与裸 Muse 的区别（对比案例）

| 场景 | 裸 Muse | 装了本技能 |
|---|---|---|
| 接到「加个功能」 | 直接写代码，写完才发现方向不对 | 先出设计：目标、约束、两三个方案及取舍，你点头再写 |
| 长任务跨会话 | 上下文一压缩，前面的决定全靠猜 | 状态落盘：目标、已完成、已确认决定、下一步写进项目文件，续做先核对仓库现状 |
| 报「做完了」 | 一句「已完成」 | 三层分开报：结果层、边界层（批准了什么、没做什么）、证据层（跑过的命令和结果、没验什么） |
| 改完自查 | 自己评自己 | 换一个没参与实现的新鲜上下文评审，先查需求符合，再查质量 |
| 修 bug | 对着症状打补丁 | 先找根因、复现、定位到具体代码路径，再 targeted 修复并重跑检查 |
| 推送 / 合并 / 部署 | 可能顺手就做了 | 永远等用户点头，边界层写明停在哪条线 |

## 可直接套用的模板入口

本技能不另发模板文件，可套用的格式都在 `20396_code_muse/SKILL.md` 里，装完直接让 Muse 按节取用：

- **状态文件模板**：「状态落盘」一节——目标、已完成、待办、已确认决定、当前分支与 commit、最近验证结果、下一步。
- **五段报告格式**：「报告格式」一节——长任务汇报的固定结构。
- **设计门禁清单**：「设计门禁」一节——开工前方案取舍与小步计划的写法。
- **证据三层**：「证据分层」一节——结果 / 边界 / 证据分开汇报的骨架。

## 它补什么

Muse 原生已有子智能体、workflow、记忆和目标跟踪。本技能只补判断层：

- 设计门禁：先出方案取舍，用户点头再写代码；计划拆小步，每步写明文件和验证
- 状态落盘：长任务状态写进项目文件，断了能续，续做先核对仓库现状
- 证据三层：结果层、边界层、证据层分开，不混写、不冒充批准
- 新鲜上下文评审：换没参与实现的新上下文，先查需求符合，再查质量
- 调试纪律：先找根因再修，不对症状打补丁
- 失败恢复、经验晋升、安全红线、安全更新、五段报告格式

## 来源

骨架蒸馏自作者的 long-horizon-engineering（LHE）；机制思想反向蒸馏自公开项目 superpowers、ECC、claude-mem 的公开说明。全部思想转述，未复制任何原文、脚本或模板。

## 安装

把 `20396_code_muse/` 文件夹交给你的 Muse，让它读一遍确认无隐藏指令后安装。装完读回版本号确认。

如果这个技能帮到了你，欢迎点个 Star，让更多人看见它。
