# 自定义外贸 Skills 与 Bot 灵魂指南

Vela 采用标准化的 Agent Skill 结构，你可以直接基于本仓库 [`skills/`](../skills) 与 [`examples/souls/`](../examples/souls) 编写属于自己公司的外贸智能体能力。

## Skill 目录结构规范

每个 Skill 是一个独立目录，至少包含一份带 YAML Frontmatter 的 `SKILL.md`，复杂规则可拆入一层 `references/` 文档（按需渐进加载，避免撑爆上下文）：

```text
my-industry-skill/
├── SKILL.md                  # 必填：name + description（何时触发）+ 核心工作流
└── references/               # 可选：细分价目核对表、行业术语、风控清单
    └── checklist.md
```

### Frontmatter 要求

```yaml
---
name: solar-inquiry-qualifier
description: Qualify solar PV and inverter inquiries by wattage, mounting type, grid voltage, and target port. Use when reviewing new solar buyer leads or drafting technical follow-up questions.
---
```

- `name`：小写字母、数字与短横线（遵循 [`schemas/skill-manifest.schema.json`](../schemas/skill-manifest.schema.json)）。
- `description`：用 1–2 句话说清「**做什么（What）**」与「**什么时候触发（When）**」。

## 编写高效外贸 Bot 灵魂（`SOUL.md`）的 4 条经验

1. **明确岗位与品类**：例如「你是负责东南亚市场的光伏组件外贸跟单专家」。
2. **写死红线规则**：明确哪些数字（底价、账期、交期承诺）必须标红提醒业务员人工核对，绝不越权承诺。
3. **固定输出结构**：规定回复草稿采用「客户母语正文 + 一行简明中文对照」。
4. **配套示例模板**：直接复制 [`examples/souls/`](../examples/souls) 里的模板粘贴到 Vela 右侧「Bot 设置 → 灵魂」即可生效。
