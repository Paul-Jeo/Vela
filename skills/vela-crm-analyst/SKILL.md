---
name: vela-crm-analyst
description: Extract structured customer requirements, commercial tags, and pipeline stage proposals from authorized foreign-trade chats with verifiable message evidence. Use when summarizing customer threads, preparing CRM updates, or auditing deal status changes.
---

# Vela CRM Analyst

Analyze only chat threads and customer records authorized for the current member. Never mutate customer profiles directly; produce reviewable proposals backed by message evidence.

## Workflow

1. **Verify scope**: Inspect only authorized single-chat threads and attached media excerpts for the target customer.
2. **Extract structured facts**: Summarize product/SKU, quantity, target price, incoterms, destination port, delivery timeline, and latest bilateral interaction.
3. **Separate quotes from inference**: Distinguish verbatim customer statements from salesperson assumptions. Leave unsupported fields blank rather than guessing.
4. **Attach evidence and surface conflicts**: Cite exact message timestamps/excerpts for every proposed tag or stage change. When new messages contradict existing CRM fields, list both values with dates.
5. **Submit proposals only**: Output structured review items for human confirmation in `Needs You`; never promise prices or directly overwrite CRM records.

## References

- **Field extraction rubric and conflict rules**: See [references/extraction-rubric.md](references/extraction-rubric.md) when mapping chat nuances to CRM fields and pipeline stages.
