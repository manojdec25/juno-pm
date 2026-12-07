# AI PRD · Juno

> Module 3 · Write an AI PRD Engineers Can Build from. The AI product requirements doc specifying all six harness surfaces for the **Juno PM** application (RocketShip's Slack-to-Jira Signal Synthesis & Feedback Theming assistant).

## Problem & user

**User:** RocketShip Product Managers managing enterprise B2B SaaS accounts, active Jira backlogs (`RSHIP`), and shared Slack Connect channels (`#ext-*`) under an engineering and PM hiring freeze.

**Problem:** Rapid enterprise growth has created **Signal Collapse**. P0 blockers, UX bugs, compliance requirements, ambiguous customer questions, and unverified commercial/SLA requests arrive continuously across `#ext-*` Slack threads faster than PMs can triage them (~18–24 hour median signal-to-ticket lag; ~6 hours/week of manual copy-pasting). Without a governed triage layer, critical trust blockers slip, engineering capacity is threatened by premature AI asks or unverified sales commitments, and the backlog fills with unprioritized noise.

**Solution (Juno PM Application):** A semi-autonomous (Level 2, human-in-the-loop) AI Associate PM web application and Slack-connected workflow that ingests raw `#ext-*` Slack transcripts (via copy/paste, file upload, or Slack API), cross-references them against RocketShip's strategy, roadmap, and engineering capacity constraints, and outputs prioritized, citation-backed Jira ticket drafts (`.md` / `.html` and staged Jira payloads) while halting for human PM review on Jira writes, ambiguous requests, and legal/contractual escalations.

## The harness

| Surface | Specification |
| :--- | :--- |
| **01 Context** | Whitelisted `#ext-*` Slack Connect threads (or uploaded/pasted transcripts), Jira Cloud (`RSHIP` Epics & active backlog), Notion Product Strategy One-Pager (P0–P3 framework), Q3/Q4 Roadmap, Engineering Capacity Note, and Sales Pipeline Snapshot; excludes DMs, `#legal-*`, billing/contracts, and the unsharded reporting DB. |
| **02 Tools** | Read-only fetchers (`slack.read_thread`, `jira.search_issues`, `notion.read_rubric`), internal drafter (`juno.draft_ticket_table`), and human-gated writer (`jira.create_issue`), all returning strict structured status/count schemas. |
| **03 Loop** | Single-agent ReAct loop capped at `max_turns: 5`, `30s` hard wall-clock timeout, p95 latency `< 12s`, and cost `< $0.08/run` (`$0.15` hard cap); hard abort on 2x consecutive Slack failure, 2x verification failure, or `> 200` unchunked messages. |
| **04 Memory** | Turn-level raw transcripts (24h TTL); session-level unapproved drafts (7d TTL); team-level `slack_ts → jira_key` dedup map (90d TTL), daily-synced capacity constraints, and PM override logs (180d TTL). Canonical docs > Human PM > Juno. |
| **05 Permissions** | `read: auto` · `draft: auto` · `write: confirm` · `send: blocked` |
| **06 Verification** | Two-stage gate (deterministic schema/enum validator + verbatim `@username [timestamp]` grounding & legal/capacity guardrail check) with High/Medium/Low confidence routing and fail-loudly read-only fallback. |

## 01 Context · Data Requirements

- **Required sources:**
  - **Slack Enterprise Grid (Slack Connect) & App Input:** Whitelisted customer channels matching `#ext-*` (e.g., `#ext-acme-rocketship`) via Slack Conversations API (`channel_id`, `thread_ts`, `user`, `text`), plus manual text paste or `.txt`/`.md` transcript upload in the Juno PM UI.
  - **Jira Cloud (`RSHIP` Project):** Active Epics, open Bugs, and Feature backlog items for duplicate detection and signal-volume linking.
  - **Notion Product Workspace:** Canonical `RocketShip Product Strategy One-Pager` (P0–P3 Strategic Priority Framework), `Q3/Q4 Roadmap`, `Engineering Capacity Note` (pod bandwidth and infrastructure freezes), and `Sales Pipeline Snapshot` (flagged at-risk renewals and active deal blockers).
- **Deliberate exclusions:**
  - **Legacy Reporting Database:** Excluded from all direct queries because Platform & Infra has frozen new read/write load until Q4 table sharding ships.
  - **Salesforce / Billing / Contract Repositories:** Excluded so Juno never accesses, leaks, or fabricates ARR figures, invoices, or contractual SLA terms.
  - **Private Slack DMs & Sensitive Internal Channels (`#legal-*`, `#finance-*`, `#hr-*`, `#exec-*`):** Excluded to prevent exposure of confidential legal, HR, or financial data.
- **SLA of truth:**
  - **Slack threads:** Real-time on-demand fetch (`< 1 minute` lag for manual triggers; 15-minute polling for scheduled digests).
  - **Jira Cloud (`RSHIP`):** Synced every 15 minutes or queried live via JQL during deduplication.
  - **Notion Strategy, Roadmap, Capacity & Pipeline docs:** 24-hour cache with manual invalidation whenever leadership updates priorities or capacity limits.
- **When a source is unreachable:**
  - **Primary source (Slack) unreachable:** Fail loudly. Halt immediately and return `SOURCE_UNREACHABLE: Slack`—never guess or fabricate transcript content.
  - **Secondary source (Jira or Notion) unreachable:** Degrade gracefully. Complete the synthesis using the last cached Priority Rubric, skip live Epic deduplication, and prepend a visible `[DEGRADED MODE]` banner so the PM knows live roadmap and capacity checks were bypassed.

## 02 Tools · System Capabilities

- **The verb list (with structured success/failure outputs):**
  - `slack.read_thread(channel_id, thread_ts, lookback_hours)` — **`read`** | Fetches raw messages, handles, and timestamps. Returns `{status: "ok", message_count, messages}` (`0` messages returns `empty_error`, never silent success) or `{status: "error", error_code, retryable}`.
  - `jira.search_issues(jql_query, max_results)` — **`read`** | Searches `RSHIP` Epics and open issues for deduplication. Returns `{status: "ok", match_count, issues}` or `{status: "degraded", error_code: "JIRA_UNREACHABLE", fallback: "skip_dedup"}`.
  - `notion.read_rubric(page_id)` — **`read`** | Retrieves P0–P3 definitions and active pod constraints. Returns `{status: "ok", last_updated, rubric_version, rules}` or `{status: "degraded", error_code: "NOTION_UNREACHABLE", fallback: "use_cached_rubric"}`.
  - `juno.draft_ticket_table(tickets_json, formats)` — **`draft`** | Generates the inline-editable 5-column Markdown table, downloadable `.md` / `.html` artifacts, and staged Jira payloads. Returns `{status: "ok", row_count, schema_valid: true, artifacts}` or `{status: "validation_failed", failed_rows, error_reasons}`.
  - `jira.create_issue(project_key, issue_payload)` — **`write`** | Creates a new Jira issue or appends a signal link to an existing Epic. Strictly gated on explicit human PM confirmation. Returns `{status: "created", jira_key, url}` or `{status: "blocked_or_failed", error_code, detail}`.
- **Deliberate omissions:**
  - `slack.post_external_message`, `email.send`, and `intercom.reply`: Omitted so Juno is architecturally incapable of replying to enterprise customers, leaking internal debates, or making unapproved product commitments.
  - `reporting_db.query`: Omitted to enforce Platform & Infra's hard freeze on reporting database load until Q4 sharding completes.
  - `jira.delete_issue` and `jira.update_sprint`: Omitted so Juno can never wipe backlog history or disrupt active engineering sprints.

## 03 Loop · AI Costs & Latency

- **Turn ceiling:** Single-agent ReAct loop capped at **`max_turns: 5`** per synthesis request (`30s` hard wall-clock timeout).
  - *Happy path (3 turns):* Turn 1 fetches Slack thread + Notion rubric; Turn 2 extracts signals and checks Jira for duplicates; Turn 3 drafts the structured table and passes verification. Turns 4–5 are reserved strictly for automated verification repair.
- **Escalation trigger (early abort & human hand-off):**
  - Any mention of contracts, legal review, SLA penalties, renewals, billing/invoices, or regulatory compliance immediately flags the row as `Escalation (HUMAN PM HAND-OFF)` and disables `Push to Jira`.
  - Underspecified or ambiguous complaints (e.g., *"the export thing from last week"*) trigger `NEEDS CLARIFICATION` instead of guessing.
  - Early abort fires if `slack.read_thread` fails 2x in a row, verification fails twice (1 initial + 1 retry), run cost hits `$0.15`, or input exceeds 200 messages without PM confirmation to chunk.
- **Latency and cost target:**
  - **Latency:** p95 end-to-end latency **`< 12 seconds`** for a standard 50-message Slack thread, with streaming time-to-first-token `< 1.5s`.
  - **Cost:** **`< $0.08`** per completed synthesis on the 3-turn happy path (`$0.15` hard ceiling on a 5-turn retry). Controlled via prompt caching on static strategy/rubric docs, tiered model routing (deterministic Python/regex for schema checks, lightweight model for verification, reasoning model strictly for synthesis), and the hard 5-turn cap.

## 04 Memory · Data Requirements

- **What persists, at what scope:**
  - **Turn scope (Working):** Raw Slack transcript text and live tool responses.
  - **Session scope:** Active draft ticket table and inline PM edits, priority overrides, or row deletions prior to Jira push.
  - **Team scope (Episodic & Semantic):** Signal-to-Jira deduplication map (`slack_channel_id + thread_ts → jira_key`), active operational/capacity constraints, and logged PM override diffs for offline evals.
- **Expiry (TTL):**
  - **Raw Slack transcripts & turn state:** **24 hours** (hard-purged to minimize customer data/PII retention).
  - **Unapproved session drafts:** **7 days** (auto-cleared if not pushed to Jira).
  - **Team deduplication map (`slack_ts → jira_key`):** **90 days**.
  - **Operational constraints (e.g., Q3 reporting DB freeze):** Daily sync; retired immediately upon supersession.
  - **PM override logs & rubric rules:** **180 days** (reviewed semi-annually by Product Ops).
- **Write rules:**
  - **Authority hierarchy:** **Canonical source docs** (Strategy, Roadmap, Engineering Capacity) **>** **Human PM corrections** **>** **Juno's stored output**.
  - Whenever a human PM edits a priority, reclassifies a ticket type, or deletes a row, the human state immediately becomes authoritative, is never reverted by Juno, and marks the prior model output as `superseded` to preserve an audit trail for evals. Juno cannot modify canonical Notion/Jira policy docs from chat threads.

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
| :--- | :--- |
| **`read`** | `auto` |
| **`draft`** | `auto` |
| **`write`** | `confirm` |
| **`send`** | `blocked` |

**Justification:**
- **`read` (`auto`):** Runs under a scoped, least-privilege `juno-pm-bot` service account limited to whitelisted `#ext-*` channels, Jira `RSHIP`, and Notion Product Workspace. Zero mutation risk and required to eliminate manual copy-pasting.
- **`draft` (`auto`):** Generating inline-editable Markdown/HTML tables and staged Jira payloads has zero external blast radius and is 100% discardable.
- **`write` (`confirm`):** Calling `jira.create_issue` mutates engineering's source of truth. Requiring 1-click human PM confirmation prevents hallucinated P0s or duplicate tickets from polluting active sprints.
- **`send` (`blocked`):** Replying in `#ext-*` Slack Connect channels or emailing customers carries irreversible commercial, legal, and reputational blast radius. Blocking `send` at the harness layer guarantees Juno cannot speak to customers even under prompt injection.

## 06 Verification · AI Testing & Measurement

- **The check before output ships:** Every draft passes a two-stage gate before rendering to the PM:
  1. **Deterministic Schema & Enum Check (100% pass bar):** Valid 5-column Markdown table (`Ticket Type`, `Priority`, `Ticket Title`, `Actionable Description`, `Source Signal & Citation`) with zero introductory filler. `Ticket Type` strictly in `{Bug, Improvement, New Feature, Escalation}`; `Priority` strictly in `{P0, P1, P2, P3, NEEDS CLARIFICATION}`.
  2. **Grounding, Capacity & Confidence Check (100% pass bar):** Every row cites a verbatim `@username` and `[timestamp]` from the input transcript; zero invented ARR/PII/requirements; zero drafted external comms; respects active pod freezes. Rows are routed by confidence:
     - *High confidence:* Auto-drafted and queued for 1-click PM confirmation.
     - *Medium confidence* (borderline priority, possible duplicate, or `[DEGRADED MODE]`): Flagged `[NEEDS PM REVIEW]` with explicit uncertainty notes.
     - *Low confidence* (vague request or legal/SLA trigger): Routed to `NEEDS CLARIFICATION` or `Escalation (HUMAN PM HAND-OFF)` with `Push to Jira` disabled.
- **Failure behaviour:** Silently dropping rows or shipping unverified output is strictly prohibited.
  - **Attempt 1 failure:** Harness injects the exact validation error back into the model for 1 automated repair turn (within the 5-turn ceiling).
  - **Retry failure (or timeout/turn cap):** Execution halts. UI renders a prominent `[VERIFICATION FAILED]` banner naming the exact broken rule, displays the raw draft in read-only mode with `Push to Jira` disabled, and logs the trace for engineering triage.

## Eval plan

Anchored across the three-layer AI Eval Stack, governed by the formal human rubric in `05-evals/human-rubric.md` and the 30-day pilot Metrics Plan:
- **Component-Level (Automated):** CI/CD regression suite running golden Slack transcripts against schema enums, verbatim citations, `NEEDS CLARIFICATION` handling, and zero-external-comms guardrails.
- **System-Level (Human Rubric — `05-evals/human-rubric.md`):** Weekly audit of 15 syntheses (10 random + 5 PM-overridden/retried) scored by the owning PM plus a bi-weekly rotating Senior PM/Eng Lead overlap. **Pass bar:** Average `≥ 4.0` across 1–5 scale dimensions (*Prioritization & Strategy Alignment*, *Signal Completeness & Ambiguity Handling*, *Engineering Actionability*) with no score `< 3`, and 100% pass on both Yes/No deal-breakers (*Source Grounding & Citations* and *Boundary & Escalation Safety*).
- **Online Evals (Metrics & Stop Line):** Target `< 2 hours` median signal-to-ticket lag (`< 15 min` for P0s), `< 2 hours
