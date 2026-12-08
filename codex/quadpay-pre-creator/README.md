# quadpay-pre-creator

Claude Code skill that automates Production Release Enablement (PRE) ticket creation for Zip/Quadpay sprint releases.

## What it does

- Creates PRE tickets in Jira with all required custom fields populated
- Links sprint work items to the PRE via Polaris work item links
- Maintains clone chain between consecutive sprint PREs
- Auto-groups sprint items into work areas for the Initiative Description
- Carries forward services, pipelines, and Dynatrace links from the previous PRE
- Idempotency guard: won't create a duplicate PRE for the same sprint

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed
- Atlassian MCP server configured with **read and write** tools enabled:
  - `createJiraIssue`
  - `editJiraIssue`
  - `createIssueLink`
  - `getJiraIssue`
  - `searchJiraIssuesUsingJql`
- Access to the Jira PRE project and relevant sprint boards

## Installation

```bash
cd ~/.claude/skills
unzip /path/to/quadpay-pre-creator.zip
```

This extracts as `~/.claude/skills/quadpay-pre-creator/`. Claude Code picks it up automatically — no restart needed.

## Usage

### Interactive (manual)

Just tell Claude what you need:

```
Create a PRE for the Underwriting KYC BE board, sprint FY26_Underwriting_S22
```

If a team config exists, it auto-derives sprint number, dates, field values, and links. If not, it walks through the manual workflow — inspecting recent PREs for style and asking for details.

### Automated (team config)

When a team config exists in `teams/`, the skill:

1. Finds the latest PRE in the chain
2. Derives the next sprint number (N+1)
3. Checks for duplicates (stops if PRE already exists)
4. Queries sprint items
5. Carries forward services/pipelines from previous PRE
6. Auto-groups items by summary pattern matching
7. Creates the PRE with all fields and links

Invoke with just:

```
Create the next PRE for Underwriting KYC BE
```

## File structure

```
quadpay-pre-creator/
  SKILL.md                          # Skill definition (loaded by Claude Code)
  README.md                         # This file
  references/
    pre-jira-rest.md                # PRE custom field IDs, link types, ADF format
  teams/
    underwriting-kyc-be.json        # Team-specific config (constants, patterns, fields)
  agents/
    openai.yaml                     # OpenAI agent config (if using Copilot)
```

## Team config

Each team gets a JSON file in `teams/` that encodes:

| Section | Purpose |
|---------|---------|
| `sprint` | Sprint naming pattern, duration, project key |
| `pre` | PRE summary pattern, duplicate-check JQL, previous-PRE JQL |
| `fields` | Static field values: assignee, change area, criticality, Dynatrace dashboard |
| `links` | Link type names (Polaris work item link, Cloners) |
| `auto_grouping` | Summary-matching patterns to group items into work areas |
| `carryover_services` | Services that appear in nearly every sprint |

### Adding a new team

1. Copy `teams/underwriting-kyc-be.json`
2. Update all fields for the new team's board, sprint naming, and PRE patterns
3. Set `fields.assignee_account_id` to the PRE owner's Jira account ID
4. Populate `auto_grouping.patterns` based on the team's typical work area prefixes
5. Set `carryover_services` to services that appear in most sprints

### Personalizing an existing config

If you're a different person using this for the same team, update:

- `fields.assignee_account_id` — your Jira account ID

Find your account ID:
```
Search for your name in Jira MCP: lookupJiraAccountId with your email
```

## PRE fields populated

| Field | Source |
|-------|--------|
| Initiative Description | Auto-grouped from sprint items |
| Services used | Carried forward + new services from sprint |
| Azure Pipeline(s) | Carried forward + TBD for new services |
| Risk Acknowledgement/Tradeoffs | Derived from sprint item analysis |
| Rollback Plan | Template + new service rollback paths |
| Dynatrace Monitor URL | Carried forward from previous PRE |
| Change Area | From team config |
| Change Criticality | From team config |

## Jira link types used

- **Polaris work item link**: PRE "implements" → sprint item "is implemented by"
- **Cloners**: new PRE "clones" → previous PRE "is cloned by"
