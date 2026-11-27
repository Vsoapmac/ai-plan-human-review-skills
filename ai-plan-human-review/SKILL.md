---
name: ai-plan-human-review
description: Use when a user expresses a new need, feature idea, desired improvement, or coding task; asks to implement, write, modify, or refactor; continues after a change proposal; or asks to assess or review AI-generated changes. Trigger on intent, not specific keywords.
---

# AI Plan Human Review

用户表达希望新增、实现、编写、修改、重构或改进某项功能/产品/代码时，始终进入本 skill；不要求用户使用“需求”“帮我实现”等特定关键词。即使用户只提出简短、口语化或尚未成形的想法，也先按下面的阶段路由处理，不因任务看似简单而漏掉。

## 阶段路由

1. **需求分析**：用户提出新产品、功能设想、改进目标，或任务目标/使用场景/验收标准仍不清楚时，使用 `references/requirement.md`。将需求澄清到足以形成已确认或明确标注未决项的需求基线；用户要求跳过提问时，按该文件给出暂定分析。
2. **文件实现**：用户明确要求对现有项目进行编码实现，或需求基线已足以提出具体文件改动时，使用 `references/implementation.md`。实现阶段按其中流程调查项目、提出改动清单、等待批准、实施并验证。
3. **AI 改动审查**：用户要求判断 AI 已做出的代码改动是否合理时，使用 `references/implementation.md` 中的改动审查规则；仅审查时不擅自修改。用户要求修复时，再进入文件实现流程。
4. **需求与实现衔接**：若实现分析发现缺失信息会改变功能行为、范围或验收，返回需求分析补充确认；不得自行把未确认内容当作需求。

纯知识问答、代码解释，或不涉及修改的故障排查，不强制进入文件实现审批流程。若对话中用户进一步要求新增或修改代码，立即按阶段路由进入本 skill 对应流程。
