# PRE Jira REST Notes

Read this only when Atlassian MCP does not expose enough detail to finish the PRE cleanly.

## Auth

Use environment variables already present in the shell when available:
- `ATLASSIAN_BASE_URL`
- `ATLASSIAN_USERNAME`
- `ATLASSIAN_API_TOKEN`

Build Basic Auth from `username:token`.

## Useful Jira REST endpoints

Get active sprint for a board:

```text
GET /rest/agile/1.0/board/{boardId}/sprint?state=active
```

Get sprint issues for that exact board sprint:

```text
GET /rest/agile/1.0/board/{boardId}/sprint/{sprintId}/issue?maxResults=100&fields=summary,status,assignee,labels,components,description,issuetype,parent,customfield_10014,customfield_10016,customfield_10020
```

Read a Jira issue with rendered fields and field-name mapping:

```text
GET /rest/api/3/issue/{issueKey}?expand=renderedFields,names
```

Update a Jira issue:

```text
PUT /rest/api/3/issue/{issueKey}
```

Create an issue link:

```text
POST /rest/api/3/issueLink
```

Search Jira with POST body instead of deprecated GET forms:

```text
POST /rest/api/3/search/jql
```

## PRE field ids observed in this org

These ids are org-specific. Reconfirm with `expand=names` if anything looks stale.

- `customfield_10446` = `Initiative Description`
- `customfield_10447` = `Services used`
- `customfield_10450` = `Azure Pipeline(s)`
- `customfield_10829` = `Risk Acknowledgement/Tradeoffs`
- `customfield_10482` = `Rollback Plan`
- `customfield_10895` = `URL to Dynatrace Monitor to validate performance post-release`

## Issue link used by current PRE flow

Observed link type:
- id: `10010`
- name: `Polaris work item link`
- outward text from PRE: `implements`
- inward text on work item: `is implemented by`

Recommended POST body:

```json
{
  "type": { "id": "10010" },
  "outwardIssue": { "key": "PRE-1964" },
  "inwardIssue": { "key": "SBU-1288" }
}
```

Use the PRE as the outward issue and the sprint item as the inward issue.

## ADF shape for PRE rich-text fields

For these PRE fields, a simple ADF document usually works well:

```json
{
  "type": "doc",
  "version": 1,
  "content": [
    {
      "type": "paragraph",
      "content": [
        { "type": "text", "text": "line 1" },
        { "type": "hardBreak" },
        { "type": "text", "text": "line 2" }
      ]
    }
  ]
}
```

Practical notes:
- Plain `text` plus `hardBreak` is the safest default.
- Jira will auto-link raw URLs rendered inside text.
- If you need multiple paragraphs, use multiple paragraph blocks.
- Read the issue back with `expand=renderedFields` after update and fix formatting quirks immediately.
