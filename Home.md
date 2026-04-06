# Federated Support Tool Standard for Micro-Product Teams
 
**Proposal · Internal Platform · Draft v1.0 · April 2026**
 
---
 
## Overview
 
A common specification enabling every product team to ship their own AI-powered incident investigation tool — with a shared contract, consistent outputs, and an orchestration layer that unifies them for operations.
 
| Attribute | Value |
|---|---|
| Teams in scope | 30 product teams |
| Approach | MCP + multi-agent hierarchy |
| Agent behaviour | Read-only · suggest actions only |
| Stack | Custom internal (Splunk, DB, Deploy API, Knowledge base) |
 
---
 
## Why This, Why Now
 
### Today's pain
 
- Incidents require deep knowledge of each team's domain
- Ops team bridges 30 different runbook formats
- Root cause investigation is sequential, manual, and slow
- Cross-service cascades take hours to untangle
- On-call fatigue from false-positive pages
 
### With this standard
 
- Each team ships a self-contained investigation agent
- Ops gets a unified interface across all 30 products
- Parallel investigation — all agents run simultaneously
- Structured output enables automated triage and routing
- Teams stay autonomous; ops gains leverage
 
---
 
## Architecture: Two-Tier Agent Hierarchy
 
Each micro-product team owns and operates a `support_tool` — a self-contained MCP server exposing a single investigation endpoint. The ops-level orchestrator treats each `support_tool` as a tool call, dispatches them in parallel, and synthesises a unified incident report.
 
```
                    ┌──────────────────────────┐
                    │     Ops Orchestrator      │
                    │  Receives incident ·      │
                    │  dispatches · synthesises │
                    └────────────┬─────────────┘
                                 │
              ┌──────── dispatched in parallel ────────┐
              │              │              │           │
              ▼              ▼              ▼           ▼
      ┌──────────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐
      │payments-svc  │ │orders-svc│ │ auth-svc │ │+ 27 more...  │
      │ support_tool │ │support.. │ │support.. │ │same contract │
      └──────┬───────┘ └────┬─────┘ └────┬─────┘ └──────────────┘
             │              │             │
             ▼              ▼             ▼
      Internal multi-agent orchestrator (team-owned)
      ┌────────────┐ ┌─────────────┐ ┌──────────────┐
      │ logs_agent │ │deploy_agent │ │runbook_agent │
      └─────┬──────┘ └──────┬──────┘ └──────┬───────┘
            │               │               │
      ┌─────▼──┐  ┌──────────▼─────┐  ┌─────▼──────────┐
      │ Splunk │  │   Deploy API   │  │ Knowledge base │
      └────────┘  └────────────────┘  └────────────────┘
            +  Database  +  Service registry
 
                         │
                         ▼
         Unified investigation report → human approval
```
 
---
 
## The Standard Contract
 
Every team's `support_tool` accepts a common input and returns a common output. Internal implementation is the team's own concern. The ops orchestrator only ever sees this contract — never raw logs or team-internal details.
 
### Input schema (ops orchestrator sends)
 
```json
{
  "service_id":    "payments-svc",
  "incident_id":   "INC-4821",
  "severity":      "P1",
  "triggered_at":  "2026-04-05T10:32:00Z",
  "alert_summary": "Error rate > 5% for 3 minutes",
  "lookback_mins": 60
}
```
 
> Teams may add optional fields to the input. They must not remove required fields.
 
### Output schema (ops orchestrator reads)
 
```json
{
  "service_id":         "payments-svc",
  "likely_cause":       "Deploy #d-992 changed gateway timeout config",
  "confidence":         "high",
  "evidence":           ["847 FATAL errors matching 'gateway timeout'", "Deploy at 10:18 UTC, errors at 10:32 UTC"],
  "suggested_actions":  ["Rollback deploy #d-992", "Page on-call engineer"],
  "escalate_to":        "@jane.doe #team-payments",
  "investigation_ms":   3420
}
```
 
### What teams are NOT allowed to do
 
- Return raw log lines in the output — summaries only
- Expose direct database or Splunk credentials via the tool
- Take automated remediation actions without human approval
- Deviate from the output schema keys (this breaks the orchestrator)
 
---
 
## Internal Architecture: What Lives Inside Each support_tool
 
Teams are free to implement their internal orchestrator however they like, but the spec recommends a three-agent pattern. Each agent is scoped to one data source, runs independently, and hands a structured mini-report up to the internal coordinator.
 
### `logs_agent` · sub-agent · Splunk
 
Queries the team's Splunk index for the incident time window. Clusters errors by type, identifies the dominant error pattern, counts occurrences.
 
**Returns:** error type, count, first/last seen, representative stack trace (truncated). Never returns raw log dumps.
 
### `deploy_agent` · sub-agent · Deploy API
 
Fetches the last N deployments for the service. Diffs config and dependency changes. Correlates deploy timestamps against error onset.
 
**Returns:** deploy ID, timestamp, change summary, correlation score. Flags any deploy within 30 minutes of incident onset.
 
### `runbook_agent` · sub-agent · Knowledge base
 
Semantic search over the team's internal runbooks and past incident reports using the dominant error pattern as the query.
 
**Returns:** matched runbook title, relevance score, remediation steps as an ordered list. Flags if no match found — signals a new failure mode.
 
### `internal_coordinator` · orchestrator
 
Runs all three agents in parallel. Synthesises their outputs into a single investigation summary. Assigns a confidence score based on agreement between agents. Formats the standard output schema and returns it to the ops orchestrator. Adds investigation timing metrics.
 
---
 
## Example Investigation Report
 
```
## Incident INC-4821 — payments-svc — P1
 
Summary: Error rate spiked to 8.3% at 10:32 UTC.
 
Likely cause: Deploy #d-992 (10:18 UTC) changed the payment gateway
timeout config. Errors started 14 minutes after deploy.
 
Supporting evidence:
  - 847 FATAL errors matching "gateway timeout" in logs
  - No errors in upstream auth-service or order-service
  - Runbook "payment-gateway-timeout-recovery" matches this pattern
 
Suggested actions (awaiting human approval):
  1. Rollback deploy #d-992 on payments-svc
  2. Page on-call: @jane.doe (#team-payments)
 
Confidence: High
Investigation time: 3.4s
```
 
---
 
## Rollout Plan
 
### Phase 1 — Pilot (2 teams) · Weeks 1–6
 
- Select two high-incident-volume teams
- Build and validate the contract schema
- Stand up a minimal ops orchestrator
- Measure investigation time vs. baseline
- Gather team feedback on tooling friction
 
### Phase 2 — Early adopters (10 teams) · Weeks 7–16
 
- Release scaffold SDK and starter template
- Onboard 8 more volunteer teams
- Build shared service registry
- Add cross-service correlation to orchestrator
- Publish internal docs and onboarding guide
 
### Phase 3 — Full rollout (all 30 teams) · Weeks 17–28
 
- Mandate `support_tool` in team delivery checklists
- Integrate with existing alerting (PagerDuty, etc.)
- Enable suggested-action approval workflow
- Retrospective: measure MTTR reduction
- Evaluate scope for auto-remediation
 
---
 
## Governance: Responsibilities at Each Level
 
| Owner | Responsibility |
|---|---|
| Each product team | Build and maintain their `support_tool`. Keep runbooks current. Ensure data source connectors stay live. Own the quality of their investigation output. |
| Platform team | Own the contract schema and versioning. Provide the scaffold SDK and starter template. Run the ops orchestrator. Publish onboarding docs. |
| Operations team | Primary consumers of the unified report. Provide feedback on investigation quality. Manage the human approval workflow for suggested actions. Own escalation decisions. |
| Schema changes | All output schema changes require a deprecation notice with a 4-week migration window. Breaking changes increment the major version. Teams pin to a version; platform supports N-1. |
 
---
 
## Risk Register
 
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Stale runbooks → wrong root cause | High | High | Runbook freshness score in output; block teams with stale docs from being included in report |
| Teams don't maintain their tool | Medium | Medium | Mandate `support_tool` health check in team OKRs; orchestrator marks tools as degraded if they time out |
| Hallucinated root cause misleads ops | Medium | High | Always surface confidence score and evidence chain; human approval required before any action is taken |
| Contract schema drift across teams | Low | High | Automated contract validation in CI; platform enforces schema version at orchestrator ingestion |
| Data source latency slows investigation | Medium | Low | All agents run in parallel; hard 30s timeout per tool; orchestrator proceeds with partial results |
 
---
 
## What We Need from Leadership
 
1. **Approval** to begin Phase 1 pilot with 2 volunteer teams
2. **Engineering capacity** — assign platform team resource to build the scaffold SDK (est. 2 engineers, 6 weeks)
3. **Endorsement** of the `support_tool` standard so teams prioritise it in their roadmaps
4. **Define the SLA target** for investigation time that success will be measured against
 
---
 
*support-tool-spec · v1.0 draft · April 2026*