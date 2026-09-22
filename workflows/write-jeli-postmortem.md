# Write Jeli Postmortem

Draft the content for a Jeli post-incident review (PIR) so the user can paste it into Jeli tab-by-tab. Jeli has no MCP integration available at the org level, so this skill is fundamentally a drafting exercise, not a writing-to-Jeli one.

## Inputs

Accept any of:

- a Jeli PIR URL (`https://app.jeli.io/post-incident-review/<id>/report`)
- an incident summary in prose ("decision-engine deploy on Aug 27 broke App Preapproval for 8 min")
- a Jira ticket that links to the incident
- an ongoing session where the incident and its impact have already been analyzed

If the user hasn't yet analyzed the incident (impact quantification, root cause, timeline), pause and use `dynatrace-investigation` first — a good PIR requires the evidence to already be on the table.

## Preflight — gather objective evidence

Before drafting anything, collect the following. If any are missing, ask the user or run the relevant query.

- **Deploy timeline in UTC**, and converted to the user's local timezone (usually MDT/MST for Zip US).
  - Query Dynatrace for `CUSTOM_DEPLOYMENT` events on the affected services and their paired dependencies:
    ```
    fetch events, from:now()-14d, to:now()
    | filter event.type == "CUSTOM_DEPLOYMENT" and contains(event.name, "<service-name>")
    | fields timestamp, event.name, event.description
    | sort timestamp asc
    ```
  - Capture the paired-dependency deploy timing too — often the coordination gap is more interesting than the primary deploy.
- **Incident window** — start (deploy or first error) and end (rollback complete or errors return to zero).
- **Impact numbers** — unique customers affected, failed request count, recovery cohort, estimated at-risk TTV (net of typical approval/decline rate for the endpoint in question).
- **Root cause** — the actual technical failure (missing column, wrong config, misordered dependency) AND the systemic gap that allowed it (no schema preflight, canary disabled, alerts too coarse).
- **Response actions** — rollback, forward-fix, comms, follow-up PRs.

## Jeli tabs — what each expects

### Overview

Title + short summary + severity. Keep the summary to 2–3 sentences: what happened, how long, what customer-facing surface was affected.

### Narrative

Jeli tells the incident story through six marker types placed on a timeline. Draft each marker's Summary field as markdown.

- **🌂 Opportunity Start** — one-line framing of what set the incident in motion. Include the deploy version and time.
- **🔍 Detection** — how the incident was noticed. Explicitly say whether PagerDuty paged (often it did not, and that itself is a finding). Note the contributing factors to the detection path (dilution at aggregate, canary disabled, etc.).
- **😌 Diagnosis** — how root cause was identified. Quote the exact exception signature or error message if available — it makes the marker skimmable.
- **🔧 Repair** — the fix action (usually rollback). Note the total customer-facing impact window.
- **🔑 Key Moment** — flexible marker. Common uses:
  - impact quantification completing
  - a paired-dependency deploy landing (very common for coordination-failure incidents)
  - stakeholder comms going out
  - a follow-up PR opening
  - anything that materially shaped the response arc
- **🌈 Opportunity End** — one-line wrap. What closed the incident review, what handoffs happened, what follow-ups are queued.

Multiple markers of the same type are allowed and encouraged. Prefer several small Key Moment markers over one giant one.

### People

Who was involved and in what role. This skill does not automate this — the user knows the roster.

### Takeaways

Structured Q&A fields specific to the Zip Jeli template. Each field expects a short answer with `--` separators. Draft answers to each of these, keeping them factual and concise:

- **Credit Policy Violation?** — usually No if the incident was infrastructure/exception-layer; requests failed before decisioning ran, so no credit was extended incorrectly.
- **AANs Impacted:** — usually None for the same reason (no decision was made, so no Adverse Action Notices owed or generated).
- **Requires bank partner notification?** — usually No unless funds moved or bank-partner data was affected.
- **Bug Found:** — describe the specific bug (missing column, wrong config, etc.) with the exact identifier.
- **Data privacy Impact?** — usually No unless PII crossed a trust boundary.
- **Does this involve a third party?** — usually No for internal-only incidents.
- **Incident Impact Scale:** — Low / Medium / High. Justify with numbers (customer count, duration, endpoint).
- **Root Cause Compliance:** — usually N/A unless a compliance/regulatory obligation was triggered.
- **Root Cause:** — 2–4 sentences. State the technical bug AND the systemic gap. Frame the systemic gap as a missing pipeline check, not as an individual's mistake.
- **Remediation required?** — Yes with a brief split of immediate (rollback), follow-up (cleanup PR), and longer-term (platform guardrails).
- **Type of Incident:** — one line categorizing the failure mode (production outage, degraded endpoint, data corruption, security exposure, etc.).
- **Remediation description/activities:** — numbered list of what was actually done, including comms and follow-up PRs.
- **Impact:** — restate the impact numbers concisely.
- **Target resolution date:** — leave for user to fill.
- **How was the incident identified?** — explicitly say whether it was human observation vs. automated alerting. If humans caught it, note why the automation didn't (aggregate dilution, missing signal, canary off).
- **Are there related incidents:** — leave for user unless the session context has specific related-incident links.
- **Occurred Area:** — service + specific flow (e.g. "Backend / decision-engine, App Preapproval flow").
- **Incident closure date:** — leave for user.
- **Impacted Area:** — customer-facing surface (e.g. "App Preapproval (Pay in 4 mobile app)").

### Action Items

Concrete, ownable, closable items. Do not add items that are actually multi-quarter epics or require design docs — instead, add a *scoping* item for those and reference the underlying proposal as an Attached Resource.

Good action item shapes:
- Merging an already-open PR
- Investigating and producing a scoping doc
- Auditing a specific config across services
- Cleaning up a known dead code path

Bad action item shapes:
- "Implement schema-contract preflight" — too big, requires design
- "Improve deploy safety" — not scoped
- "Add better alerting" — no owner, no target

For each accepted item, include:
- Title
- Description (1–3 sentences)
- Priority
- Owner (person or team)
- Rough due-date shape ("this sprint" / "within 2 weeks" / "scope within the quarter")

### Attached Resources

Attach:
- The impact CSV if one was generated
- The Confluence/Doc for any guardrail proposal
- The rollback build page
- The cleanup PR(s)
- A short note listing deferred/future-phase items with a pointer to where they're captured, so nothing gets lost when the Action Items list is trimmed

## Style rules

- **Blameless framing.** Names do not appear in the postmortem. Actions become passive-voice or system-attributed ("the pipeline had no automated preflight" rather than "the deploying engineer didn't run a check"). If a factual detail is pointed enough to feel accusatory (e.g. "the paired dependency sat in CI for 9 days"), reframe it as a system observation ("no automated signal exists that flags when a paired dependency is behind the code that will read it").
- **Facts stay in; framing softens.** Do not drop specifics — versions, timestamps, error signatures, customer counts — for the sake of softening. Move the finger from a person to a missing platform check, but keep the evidence complete.
- **UTC + local time.** Give both in the Narrative markers. UTC anchors the technical events; local time is what people remember.
- **Exact identifiers.** Deploy versions, ticket keys, endpoint paths, exception messages, file paths. Cheap to include, hard to reconstruct later.
- **Sub-headings inside Summary fields are fine.** Jeli's Summary supports markdown; use bullets, bold, and short code blocks where they add clarity.

## Common failure modes to avoid

- Drafting the postmortem before evidence is gathered. The narrative will feel thin and the Takeaways will hedge.
- Confusing service-level and endpoint-level metrics. If the aggregate looks fine but a single endpoint blew up, spell out the dilution mechanism.
- Padding Action Items to seem thorough. A postmortem with 3 real action items beats one with 9 items that will never close.
- Missing the paired-dependency timeline. Coordination-failure incidents usually have a second deploy event that's more revealing than the primary one — query Dynatrace for both services.
- Assuming "canary was on" or "alerts fired" without checking. Look at the actual values.yaml / MetricTemplate config in the repo before making claims.

## Outputs

Deliver copy-pasteable content, section by section, in the order the user is filling in Jeli. Do not attempt to write to Jeli directly — no MCP is available. Each section should be self-contained so the user can paste one at a time without cross-references breaking.

After the drafts, offer the user knobs:
- tone (formal vs. collegial)
- length (tight vs. more evidence-heavy)
- additional Key Moment markers they might want
- whether to also draft the Overview summary or People roster
