---
name: quadpay-pre-creator
description: Create or update Quadpay/Zip Production Release Enablement (PRE) Jira tickets. Use when asked to prepare a PRE / Release Exception Request from a team sprint, board, or release scope; populate PRE custom fields such as Initiative Description, Services used, Azure Pipeline(s), Risk Acknowledgement/Tradeoffs, Rollback Plan, and Dynatrace validation links; mirror the structure of recent PRE tickets; and link sprint work items to the PRE. Prefer Atlassian and Dynatrace MCP servers, with Jira REST fallback when MCP issue bodies or custom fields are insufficient.
---

# Quadpay PRE Creator

## Overview

Build PRE tickets the way the existing Production Release Enablement board already uses them.

Prefer MCP servers first:
- Use Atlassian MCP to find the sprint scope, target PRE ticket, and recent comparable PREs.
- Use Dynatrace MCP to find dashboards, entities, and trace links for post-release validation.

If Atlassian MCP does not return issue bodies, rendered field values, or editable custom fields, fall back to Jira REST. Read [references/pre-jira-rest.md](./references/pre-jira-rest.md) only when you need the REST endpoints, PRE field ids, or issue-link payload shape.

## Team Config (Fast Path)

When a team config file exists in `teams/{team-id}.json`, use it to auto-derive most inputs instead of asking the user or searching for patterns.

### How to use team config

1. Check if a matching team config exists in `teams/` for the requested board/team.
2. If found, follow the **Automated Workflow** below instead of the manual workflow.
3. If not found, fall back to the **Manual Workflow** (original behavior).

### Team config schema

```jsonc
{
  "team_id": "underwriting-kyc-be",
  "sprint": {
    "project_key": "DQ",
    "name_pattern": "FY{fy}_Underwriting_S{n}",  // {fy} = fiscal year, {n} = sprint number
    "duration_weeks": 2,
    "start_day": "Wednesday",
    "end_day": "Thursday"
  },
  "pre": {
    "summary_pattern": "Underwriting BE KYC Sprint {n} BAU work",
    "duplicate_check_jql": "...",     // JQL with {n} placeholder
    "previous_pre_jql": "..."         // JQL to find most recent PRE in chain
  },
  "fields": { ... },                  // Static field values (change area, criticality, etc.)
  "links": { ... },                   // Link type names
  "auto_grouping": { "patterns": [...] },  // Summary-matching rules for work area grouping
  "carryover_services": [...]          // Services that appear in most sprints
}
```

## Automated Workflow (team config exists)

### Step 1. Derive sprint number

1. Query latest PRE using `pre.previous_pre_jql`.
2. Extract sprint number N from the PRE summary using the `pre.summary_pattern`.
3. Target sprint is N+1.

### Step 2. Idempotency check

**Before creating anything**, run `pre.duplicate_check_jql` with `{n}` replaced by the target sprint number.

- If a matching PRE already exists: **STOP**. Report the existing PRE key and URL. Do not create a duplicate.
- If no match: proceed.

This check is mandatory. Never skip it, even if the user explicitly says "create a new PRE." If a duplicate exists, inform the user and ask what they want to do (update the existing one, or confirm they really want a second one).

### Step 3. Collect sprint items

Query sprint items using JQL: `sprint = "{sprint.name_pattern with N+1}"`.

### Step 4. Carry forward from previous PRE

Read previous PRE's custom fields:
- `Services used` — start with this list, add new services from sprint items
- `Azure Pipeline(s)` — start with this list, add new pipelines for new services
- `Rollback Plan` — use as base, extend for new services/patterns
- `Dynatrace Monitor` — carry forward unless there's a better dashboard

### Step 5. Auto-group sprint items

Apply `auto_grouping.patterns` to each sprint item summary:
- For each item, find the first matching pattern group.
- Items that match no pattern go into an "Other" group.
- CX spreadsheet updates always get their own group with dates listed.

Build the Initiative Description from these groups. Each group becomes a paragraph:
```
{Area Name} — {High-level description of what the group does, derived from story summaries}
```

### Step 6. Derive services and pipelines

For each work area group:
1. Check if the area maps to known services from the previous PRE's Services used.
2. Check `carryover_services` for always-present services.
3. For new services being scaffolded, add with `(new)` suffix.
4. For new pipelines that can't be confirmed, mark `TBD`.

### Step 7. Build risk and rollback

- New services → note scaffolding risk, isolated deployment, scale-down rollback
- Feature-flagged work → note flag as mitigation
- Carryover work → note continued risk profile from previous sprint
- Schema/data changes → note additive nature or migration risk
- Production logic changes → note validation requirements

### Step 8. Create the PRE

Use `createJiraIssue` with:
- `summary` from `pre.summary_pattern` with N+1
- `assignee` from `fields.assignee_account_id`
- All custom fields from `fields` + derived content
- Custom fields as ADF (see [references/pre-jira-rest.md](./references/pre-jira-rest.md) for ADF shape)

### Step 9. Create all links

In parallel:
- 1 Cloners link: new PRE → previous PRE (using `links.clone_link_type`)
- N Polaris work item links: new PRE → each sprint item (using `links.work_item_link_type`)

### Step 10. Verify

Read the created PRE back and confirm:
- Total link count matches expected (sprint items + 1 clone)
- Custom fields rendered properly
- Report the PRE key and URL

---

## Manual Workflow (no team config)

Use this when no team config file matches, or when the user provides a board/sprint that doesn't have a config.

### 1. Identify the exact sprint scope

Use the exact board the user referenced. Do not approximate with a generic `openSprints()` query if the user gave a board URL or board id.

Collect:
- Source board id and project key
- Active sprint name and dates
- All current sprint issues
- Target PRE ticket key, or enough information to create/find it

Use absolute dates in the PRE wording when the request depends on "active sprint", "today", or "current".

### 2. Inspect recent PRE examples

Query recent PRE tickets in the `PRE` project with the same issue type as the target ticket and read a small set of comparable examples.

Mirror the existing PRE style:
- Keep the writing release-focused, not implementation-changelog-heavy
- Group scope by initiative or service area when that matches recent tickets
- Reuse the same level of specificity the PRE board already shows

Do not invent a new structure if recent PREs already establish one.

### 3. Build the actual release scope

Summarize the sprint into deployable areas, not just story titles.

Call out:
- Clearly deployable work
- Additive/new-service work
- Feature-flagged work
- Spike/ops/config-only items
- Stories that are still too early or too ambiguous to claim as production-ready

If some sprint items are still in `New Requests`, `In Progress`, or otherwise not obviously releasable, include them carefully:
- Note the uncertainty directly
- Do not overstate readiness
- Use `TBD` where the service, pipeline, or monitor cannot be supported from evidence

### 4. Populate the PRE fields

Fill these sections to the best supported level:
- `Initiative Description`
- `Services used`
- `Azure Pipeline(s)`
- `Risk Acknowledgement/Tradeoffs`
- `Rollback Plan`
- `URL to Dynatrace Monitor to validate performance post-release`

Standards for each section:

`Initiative Description`
- Explain the release intent at a high level
- Group related Jira items together
- Mention rollout controls such as feature flags when relevant
- Explicitly separate operational/spike items from real deployables if needed

`Services used`
- List concrete service names, one per line when possible
- Prefer the service names already used in prior PREs, repo READMEs, and pipeline names

`Azure Pipeline(s)`
- Prefer direct ADO definition links or recent build-result links when those are what comparable PREs use
- Reuse pipeline ids from existing PREs when they match the same service
- If a pipeline cannot be confirmed, say `TBD` instead of guessing

`Risk Acknowledgement/Tradeoffs`
- State the actual highest-risk area first
- Explain why the risk is acceptable or how it is mitigated
- Mention feature flags, additive-only changes, transport/library swaps, or operational maturity tradeoffs

`Rollback Plan`
- Favor existing deployment rollback paths
- For new services, note that scale-down or reverting the deployment may be enough
- Avoid destructive rollback claims unless the evidence supports them

`URL to Dynatrace Monitor to validate performance post-release`
- Prefer production dashboards or distributed tracing explorer links
- If a direct service entity is not visible yet, use adjacent upstream service traces and say so explicitly

### 5. Derive services and pipelines from evidence

Preferred evidence order:
1. Existing PRE tickets for the same service
2. Service README files
3. Service `azure-pipelines-*.yml` files
4. Jira descriptions or linked artifacts

When working in `quadpay-services`, search the repo for:
- `definitionId=`
- `Azure DevOps`
- service README pipeline tables
- `azure-pipelines-*.yml`

Treat old links as hints, not truth, if there is newer evidence.

### 6. Derive Dynatrace validation links from evidence

Preferred evidence order:
1. Existing PRE tickets for the same service
2. Dynatrace dashboards/notebooks from `find_documents`
3. Dynatrace service entities from `get_entity_id`

Good defaults:
- Service overview dashboards when they exist
- Production distributed tracing explorer links scoped to the service entity
- Customer-facing upstream service traces for brand-new services with thin telemetry

### 7. Update Jira cleanly

If Atlassian MCP can update the right fields directly, use it.

If not, use Jira REST and write the PRE fields as Atlassian Document Format (ADF), not plain strings, for rich-text custom fields. The field ids and issue-link details are in [references/pre-jira-rest.md](./references/pre-jira-rest.md).

After updating:
- Read the ticket back with rendered fields
- Check that links render properly
- Fix obvious formatting issues before stopping

### 8. Link sprint work items to the PRE

If the user asks for linking, or if that is the established pattern for the board, add Jira issue links from the sprint items to the PRE.

Use the same link type recent PREs use on this board. For the current PRE workflow, that is the `Polaris work item link`; see [references/pre-jira-rest.md](./references/pre-jira-rest.md) for the exact REST payload.

Verify the linked issue count on the PRE after creating the links.

## Quality Bar

Do:
- Run the idempotency check before creating any PRE (even in manual workflow — search for existing PREs with the same sprint number)
- Use the exact board sprint, not a rough project-level sprint query
- Prefer MCP servers whenever they are sufficient
- Fall back to Jira REST only when needed for full field bodies, rendered fields, or custom-field updates
- Be explicit about uncertainty
- Keep the PRE grounded in evidence from Jira, the repo, and Dynatrace

Do not:
- Create a duplicate PRE without explicit user confirmation
- Guess pipelines, services, or dashboards that you cannot support
- Claim a spike is a production deployment unless the evidence shows real implementation scope
- Hide that some sprint items are still not ready
- Fill PRE sections with placeholders if you can support a better answer

## Adding a New Team

To onboard a new team for automated PRE creation:

1. Copy `teams/underwriting-kyc-be.json` as a template.
2. Update all fields for the new team's board, sprint naming, PRE patterns, and field values.
3. Populate `auto_grouping.patterns` based on the team's typical work area prefixes.
4. Set `carryover_services` to services that appear in nearly every sprint.
5. Test by running the skill with the new team — it should auto-detect the config.
