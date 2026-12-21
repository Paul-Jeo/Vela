# Vela Agent Skills

本目录收录 Vela ACRM 的官方标准 Agent Skills，遵循渐进披露结构（`SKILL.md` + `references/*.md`），可直接被 Vela Bots 以及 Codex、Antigravity、Claude Code 等 Agent 工具复用与扩展。

| Skill | 适用场景 | 入口文件 |
| --- | --- | --- |
| **`vela-browser`** | 跨站查价、物流船期查询、社媒巡检及授权会话安全回复护栏 | [SKILL.md](./vela-browser/SKILL.md) |
| **`vela-crm-analyst`** | 从客户单聊中提炼结构化需求、标签、商机阶段（`S1–S5`）与客户档位（`A/B/C`） | [SKILL.md](./vela-crm-analyst/SKILL.md) |
| **`vela-followup-strategist`** | 待回复与沉默客户优先级分级、下一步动作建议与双语草稿起草 | [SKILL.md](./vela-followup-strategist/SKILL.md) |
| **`vela-quote-assistant`** | 对齐产品库与术语表，输出单证预填提案与缺失商业条件清单 | [SKILL.md](./vela-quote-assistant/SKILL.md) |

想要编写自己公司的行业 Skill？请参阅 [自定义 Skills 指南](../docs/custom-skills.md)。
