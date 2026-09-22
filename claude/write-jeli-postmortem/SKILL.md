---
name: write-jeli-postmortem
description: "Draft a Jeli post-incident review (Narrative markers, Takeaways Q&A, Action Items) from incident evidence in Dynatrace, Slack, Jira, and git. Use when the user has a Jeli PIR URL or is starting a postmortem for a recent production incident. Output is copy-pasteable content organized by Jeli tab; the user pastes into Jeli themselves (no Jeli MCP)."
---

# Write Jeli Postmortem

Read [../../workflows/write-jeli-postmortem.md](../../workflows/write-jeli-postmortem.md) before starting.
Read [../../references/token-budget.md](../../references/token-budget.md) when you need the shared token-cost model.

Token budget summary:
- Claude: `20%` session history + artifacts, `15%` workflow/reference/template, `15%` external context, `15%` tool output, `12%` coding, `10%` runtime evidence, `8%` planning, `5%` wrapper
- Codex: `28%` coding, `24%` build/test/verification, `14%` workflow/reference/template, `14%` tool output, `12%` session history + artifacts, `10%` external context, `8%` planning, `4%` wrapper

Follow the shared workflow:

- gather objective evidence (Dynatrace deploy events, impact numbers, deploy pipeline timestamps) before drafting
- draft content per Jeli tab: Narrative markers, Takeaways Q&A, Action Items
- use blameless framing — focus on systemic/pipeline gaps rather than any individual's actions
- scope Action Items to things that can actually get owned and closed, not multi-quarter epics
- output copy-pasteable content; the user pastes into Jeli (no Jeli MCP available)
