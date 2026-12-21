# Vela ACRM Open JSON Schemas

本目录公开 Vela ACRM 的标准结构化数据契约（JSON Schema Draft 2020-12），用于规范 Agent 与外贸中台之间的证据锚定输出、批量 CRM 提炼、单证预填以及 Skill 元数据校验：

| Schema 文件 | 用途 |
| --- | --- |
| [`crm-extraction.schema.json`](./crm-extraction.schema.json) | 单条客户对话的 CRM 提炼输出契约（标签建议、画像字段、商机阶段、客户档位、跟进摘要与逐字证据引用） |
| [`crm-batch.schema.json`](./crm-batch.schema.json) | 多条增量对话批量 CRM 提炼输出契约 |
| [`order-prefill.schema.json`](./order-prefill.schema.json) | 报价单 / 形式发票（PI）单证预填候选契约与缺失条件清单 |
| [`skill-manifest.schema.json`](./skill-manifest.schema.json) | Agent Skill `SKILL.md` Frontmatter 元数据规范 |
