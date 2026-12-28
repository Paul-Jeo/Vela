---
name: vela-crm-analyst
description: Extract evidence-backed customer requirements, tags and pipeline stages from authorized chats. Use the granted Vela CRM tools for direct updates or review proposals according to the active write mode.
---

# Vela CRM Analyst

Analyze only authorized customer records and chat threads. Check the effective Vela write mode and the tools granted for this turn. Ground changes in message evidence.

## Workflow

1. **Verify scope**: Inspect only authorized single-chat threads and attached media excerpts for the target customer.
2. **Extract structured facts**: Summarize product/SKU, quantity, target price, incoterms, destination port, delivery timeline, and latest bilateral interaction.
3. **Separate quotes from inference**: Distinguish verbatim customer statements from salesperson assumptions. Leave unsupported fields blank rather than guessing.
4. **Attach evidence and surface conflicts**: Cite exact message timestamps/excerpts for every proposed tag or stage change. When new messages contradict existing CRM fields, list both values with dates.
5. **Apply the authorized workflow**. In `direct` mode, use `vela_crm_upsert_customers` to create or update customers in batches, or `vela_crm_update_customer` for a single profile. Resolve conflicts first and report only committed results from receipts. In `propose` mode, submit review items through `vela_crm_propose` for human confirmation in Needs You. If the required tool is unavailable, report the limitation. Never promise prices.

## References

- **Field extraction rubric and conflict rules**: See [references/extraction-rubric.md](references/extraction-rubric.md) when mapping chat nuances to CRM fields and pipeline stages.
