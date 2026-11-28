# Jira intake, grooming, architecture review, and funding

*Detailed phased implementation plan*

**Prepared:** 28 November 2026.  
**Status:** Implementation specification; the proposed changes have not been built or deployed.  
**Destination:** `Arjun10g/files`, under `files/`.  
**Audience:** Product owner, solutions architect, application/backend engineer, AI engineer, funding owner, QA, and platform/security owners.  
**Examples:** Synthetic. No operational Jira records, employee identities, credentials, or financial records are included.

## 1. Recommendation and scope

Extend the existing intake portal into a durable, evidence-based case workflow. Keep its Flask API, browser interface, import review, deterministic estimation engines, resource allocation, and funding workspace as the starting point. Add reliable Jira synchronization, semantic interpretation of architecture diagrams, targeted clarification, versioned decisions, and actual notification delivery in controlled increments.

The AI should interpret documents, compare requirements with architecture, suggest missing information, prepare grooming material, and propose next actions. Application services should own identity, arithmetic, state transitions, approval validity, resource commitments, and external writes. A reviewer accepting a narrative or extraction must have a distinct effect from an authorized owner approving architecture, committing a resource, or authorizing funding.

Build one orchestrated workflow with focused AI steps and a shared, persistent case record. Split work into separate services only when a specific operational need—independent scaling, isolation, or ownership—justifies it. A large collection of autonomous agents is unnecessary for the initial implementation.

### 1.1 Required user outcomes

| ID | User outcome | Evidence of completion |
| --- | --- | --- |
| R1 | Intake forms and linked material can be retrieved from Jira | A reviewer can trace each normalized field to the issue/form/version that supplied it. |
| R2 | Requests can be groomed systematically | Scope, acceptance criteria, dependencies, missing items, and accountable owners appear in a reviewable brief. |
| R3 | Standard SA diagrams can be processed | Components and connections are extracted with evidence; ambiguous or unsupported details remain unresolved. |
| R4 | Staff know what is required at each stage | Each outstanding action has an owner, due rule, completion condition, and current source version. |
| R5 | Reminders and updates are actually delivered | Provider outcome, message correlation, retry state, and cancellation are recorded truthfully. |
| R6 | Employee contributions can be estimated and confirmed | Work estimates, capacity commitments, and confirmed actuals remain separately identifiable. |
| R7 | Funding can be reconciled with work | Approved allocations, estimated costs, actual spend, forecast, and gaps share a clearly defined scope, currency, and period. |
| R8 | Changes trigger the right re-review | A revised intake or diagram invalidates affected decisions without deleting historical approvals. |
| R9 | Staff can operate and recover the system | Failed jobs, ambiguous sends, stale approvals, and reconciliation gaps have visible recovery paths. |

### 1.2 Assumptions to validate

The reference connector design assumes Jira Cloud. Confirm whether the production tenant uses Cloud or Data Center before implementing endpoints, authentication, event handling, and Forms support. The actual corporate SA template, diagram legend, funding workbook, identity directory, delivery channels, and workflow approval matrix were not supplied for this plan. Proposed fields, reminder timings, thresholds, and delivery estimates therefore require the named owners' validation in Phase 0.

The existing portal archive is a concrete implementation reference, not proof that the same build is currently deployed. Inspect and compare the actual application repository before coding. Keep the operational database and original uploaded documents outside public source control.

### 1.3 Reading map

- [Existing application](#2-existing-application-what-can-be-reused), [target architecture](#3-target-architecture), and [ownership rules](#4-ownership-state-and-approvals) establish the baseline.
- [Phased roadmap](#5-phased-delivery-roadmap) gives the delivery sequence, tasks, and exit gates.
- [Jira and workflow](#6-jira-integration-durable-workflow-and-reminders), [AI and diagrams](#7-ai-grooming-and-solutions-architecture-processing), and [estimates and funding](#8-estimates-funding-and-durable-workflow-implementation) give detailed implementation contracts.
- [Integrated backlog and operations](#9-integrated-implementation-backlog-validation-and-operations) maps work to modules, validation, rollout, and recovery.
- [Decision register and sources](#10-decision-register-and-source-references) records remaining discovery inputs and evidence.

## 2. Existing application: what can be reused

This plan was grounded in a static inspection of [the application archive](intake.zip) and the companion [workforce funding plan](workforce-funding-implementation-plan.md) in this repository. The inspected repository commit and both file identities are pinned in Section 10.2. Code paths below are members of the `intake/` directory inside that archive. No live Jira, model-provider, mail-provider, or funding-system integration was exercised.

| Capability | Source inspected | Current behavior | Planned extension |
| --- | --- | --- | --- |
| Application shell | `requirements.txt`, `app/__init__.py` | Flask application with blueprints, SQLite persistence, and a static JavaScript interface | Preserve the API/UI structure; add authenticated identities, migrations, workers, and production configuration. |
| Intake import | `app/api/imports.py`, `app/services/intake_parser.py`, `app/textract.py` | Preview/review/commit flow and text/document extraction | Reuse mapping and review; add connected source versions, Forms retrieval, and diagram extraction. |
| Jira connection | `app/api/experimental.py` | Configured-host, read-only issue retrieval and local integration-session protection | Add initial sync, webhooks, reconciliation, full form answers, attachments, and controlled writes. |
| AI proposals | `app/ai/schemas.py`, `provider.py`, `context.py`, `apply.py` | Structured outputs, validation, stored runs, and explicit acceptance | Add complete evidence/version manifests, permission-aware context, and stale-run rejection at acceptance. |
| Grooming | `app/engines/grooming.py` | Deterministic scheduling and prioritization rules | Reuse scheduling; validate business calendars and add evidence-based readiness and clarification tasks. |
| SA completeness | `app/engines/sa_completeness.py` | Checks expected document sections/headings | Present as document coverage; add semantic component/interface review separately. |
| Estimates and capacity | `app/engines/l2.py`, `app/api/resources.py`, `app/schema.sql` | L2 estimation, resources, availability, and tentative/confirmed allocations | Add estimate revisions, explicit rate provenance, confirmed contributions, and version-bound approvals. |
| Funding | `app/api/funding.py`, `static/js/views/funding.js`, `app/engines/burndown.py` | Budgets, estimate lines, charges, currency groupings, and an existing hour-oriented forecast | Extend the existing workspace and preserve baseline reporting; add exact money representation and reconciled views. |
| Stages | `app/services/stage.py` | Forward stage advancement and audit entries | Add prerequisite evaluation, conflict protection, explicit reopen/review-required behavior, and Jira mapping. |
| Notifications | `app/services/derive.py`, `app/api/governance.py`, `notifications` schema | Generates queue entries; the send endpoint sets local `Sent` status | Add a real provider adapter, dispatch lifecycle, stable recipient IDs, and delivery reconciliation. |

### 2.1 Findings that change the implementation order

**The application already has a useful foundation.** Rebuilding its import, estimation, funding, and review experience would add migration work without addressing the missing behaviors.

**The current outbox is not an external delivery integration.** `send_outbox()` delegates to a status update. Phase 6 must replace that production behavior with a provider-aware dispatch process; preserve any simulation mode under an explicit label.

**Acceptance currently has broader effects than accepting prose.** `apply_change_summary()` writes component approval values from the accepted proposal and can advance an initiative to Estimation. Refactor this path early so proposed approval text cannot become an authoritative approval, and stage changes require the applicable policy checks. Preserve any valid existing business shortcut only through an explicit, authorized command.

**Current draft acceptance is protected against duplicate acceptance, but lacks a complete freshness check.** `apply_run()` claims a generated run transactionally; it does not establish that the underlying architecture, authorization, and relevant business state are still current. Add a current revision check inside the acceptance transaction.

**A compact prompt hash is insufficient as an artifact version.** The existing context builder truncates SA text in compact context. Store a hash of the complete source artifact and an explicit dependency manifest, while using a separate prompt/input hash for reproducibility.

**Shared deployment requires real identity and authorization.** The integration lab's password and the portal's persona labels do not establish employee identity or project-level access. Include this before connected multi-user operations.

**Derived demand is not a durable capacity decision.** `app/services/derive.py::rebuild_allocations()` deletes and recreates derived allocation rows and marks demand confirmed when L2 is Approved. Store resource-owner commitments separately with stable work/resource/period identity and plan revision. Rebuilds must reconcile demand against those decisions; L2 approval alone must not establish named capacity.

**Money representation requires a deliberate migration.** Existing amount/rate fields use SQLite `REAL` and Python floating-point calculations. Introduce decimal-safe calculation and persistence with reconciliation; formatting a float to two decimals does not make historical financial data exact.

## 3. Target architecture

### 3.1 Components and responsibilities

| Component | Responsibility | Initial implementation choice |
| --- | --- | --- |
| Existing portal UI | Intake review, evidence, tasks, estimates, funding, and approvals | Extend current views and add focused tabs/panels. |
| Flask application API | Authentication, authorization, validation, read models, and business commands | Keep the existing application framework. |
| Source adapters | Jira issues/forms/attachments and approved linked repositories | Small typed adapters, with environment-specific credentials and host allowlists. |
| Durable workers | Extraction, AI analysis, synchronization, dispatch, reconciliation | Separate long jobs from HTTP requests; persist job state and retry history. |
| Workflow service | Stage prerequisites, task lifecycle, approval validity, change impact | One authoritative service using transactions and case revision checks. |
| AI workflow | Intake analysis, diagram interpretation, contradictions, clarification proposals | Reuse existing provider/schema contracts; add a bounded orchestrator where needed. |
| Database | Cases, versions, evidence metadata, jobs, decisions, estimates, funding, outbox | SQLite can support a constrained local pilot; choose a managed transactional database for the agreed shared workload after migration tests. |
| Artifact storage | Original files, parsed derivatives, hashes, and retention metadata | Existing upload storage for local development; access-controlled durable object storage for shared deployment. |
| Knowledge index | Approved standards, catalogues, templates, historical examples | Start with exact filters and ordinary search; introduce embeddings when evaluation shows retrieval benefit. |
| Scheduler | Wake due tasks, refresh integrations, reconcile state | Durable scheduled jobs; time must not depend on an LLM remaining active. |
| Audit/telemetry | Business decisions, model/tool runs, delivery outcomes, recovery | Correlated event IDs and restricted operational dashboards. |

LangGraph is an optional implementation mechanism for resumable AI steps and human interruptions. Its persistence and interrupt features support that pattern, but the domain database remains authoritative for business approvals, funding, and work commitments. An external scheduler must explicitly resume timed work; saving a graph checkpoint alone does not schedule a reminder. [J7] [J9]

### 3.2 Processing topology

```mermaid
flowchart TD
    J["Jira event or scheduled reconciliation"] --> I["Persist event and load current sources"]
    I --> V["Versioned case and artifacts"]
    V --> G["Intake grooming"]
    V --> A["Architecture extraction"]
    G --> C["Compare evidence and evaluate prerequisites"]
    A --> C
    C --> Q{"Missing or conflicting evidence?"}
    Q -->|Yes| T["Owned clarification task"]
    T --> N["Scheduled notification"]
    N -->|Reply or revised artifact| I
    Q -->|No| R["Review scope and confirm estimates"]
    R --> F["Authorize funding and resource commitments"]
    F --> W["Validated Jira update and delivery handoff"]
```

The diagram is a proposed relationship between activities. The production stage names and approval conditions must come from the existing workflow configuration. A case can remain in its current business stage while a review-required flag blocks the next transition.

### 3.3 Start with these AI capabilities

1. **Intake analyst:** normalize meaning, identify contradictions and missing information, and produce a grooming brief with evidence links.
2. **Architecture reader:** extract a candidate component/interface graph using the approved SA template and legend; report uncertainty explicitly.
3. **Grooming reviewer:** compare the intake, architecture, standards, and owner responses; propose clarification tasks and readiness findings.
4. **Communication composer:** draft a specific reminder or update from an already authorized task and recipient record.
5. **Estimation assistant:** suggest work packages and comparable historical work; collect assumptions and team estimates. The estimation engine computes costs and resource totals.

These are roles within a single workflow. They can be ordinary model calls with validated outputs. Parallelize intake and diagram analysis after a common immutable source snapshot, then combine findings against that same snapshot.

## 4. Ownership, state, and approvals

### 4.1 Establish authority per field

| Information | Proposed authority | Synchronization rule |
| --- | --- | --- |
| Original Jira request fields, comments, and Jira status | Jira | Cache a source snapshot; record manual corrections as separate reviewed values with provenance. |
| Grooming interpretation, extracted claims, unresolved questions | Portal | Link every finding to source versions and review state. |
| Delivery stage | One owner chosen in Phase 0 | Document Jira-to-portal mapping; avoid two systems independently overwriting the same stage. |
| Architecture approval | Authorized SA decision in the agreed approval system | Record approver, role, decision, timestamp, and scope/artifact version. |
| Employee availability and commitments | Resource owner/system | Distinguish suggested assignment from confirmed capacity. |
| Approved funding and financial actuals | Existing authorized funding/reporting process | Reconcile to confirmed allocations and closed reporting periods. |
| AI-generated text and scores | Advisory output | Never treat generation or a confidence value as an authorization event. |

Retain raw source values alongside normalized and reviewed values. When Jira and the portal disagree, show the conflict and apply a documented resolution policy. Do not silently choose whichever value arrived last.

### 4.2 Preserve stages; add explicit prerequisites

The archive defines Intake, Grooming, Solution, Estimation, Planning, Build, QA, Release, and Closed. Extend this model with separate readiness, review, task, and integration states. For example, an initiative may be in Solution, have architecture review `needs_changes`, and have a reminder job `scheduled`; these are different facts.

| Transition | Proposed prerequisite examples | Decision owner |
| --- | --- | --- |
| Intake → Grooming | Required request fields present; duplicates and ownership resolved | Intake/process owner or configured automatic rule |
| Grooming → Solution | Scope and acceptance criteria reviewed; blocking questions resolved | Product/process owner |
| Solution → Estimation | Applicable architecture review valid for the current scope | SA/component owners |
| Estimation → Planning | Required team estimates confirmed; resource/funding prerequisites satisfied per policy | Delivery/resource/funding owners |
| Later delivery transitions | Existing delivery and release requirements | Existing accountable roles |

Do not require all funding to be committed before every planning activity unless that is the actual business policy. Model provisional planning and approved execution separately when the organization needs both.

### 4.3 Version-bound commands

Every meaningful write should include a request ID, expected case revision, relevant artifact/estimate revision, authenticated actor, action type, and idempotency key. Validate these inside a transaction. If the case changes while a reviewer is viewing it, reject or re-present the stale decision with a clear diff.

Distinguish a newly uploaded artifact candidate from the approved scope. A changed source enters `change_assessment_pending`; hold dependent new approvals, commitments, and external writes until its impact is resolved. Do not silently treat the candidate as an approved replacement. For an accepted material change, create a new scope version, retain prior approvals as history, invalidate affected prerequisites, cancel obsolete unsent tasks/messages, and request the required replacement reviews. Reopen a Jira stage only through an allowed mapped transition. For an authorized finding of semantic equivalence, record an explicit revalidation linking the prior decision to the new artifact; preserve the original approval target unchanged. The LLM can propose impact but cannot authorize equivalence by itself. Unaffected work can continue under the documented dependency policy.

## 5. Phased delivery roadmap

The sequence below is ordered by dependency and operational risk. Phases 3 and 4 can proceed in parallel after the source/version contracts are stable. Funding schema and UI work can begin alongside them after Phase 0 decisions. Actual external messaging and Jira writes arrive only after durable state, authorization, and approval semantics are proven.

### Phase 0 — Confirm the real workflow and baseline

**Goal:** Translate the described process into explicit contracts and a verified baseline.

**Tasks**

- Compare the deployed application or working repository with the inspected archive; record the baseline commit and schema version.
- Walk one complete request with the intake owner, SA, delivery lead, funding owner, and monthly reporting owner. Include a rejected or changed request.
- Obtain sanitized examples of each supported Jira intake type, SA template/legend, estimates sheet, funding record, and monthly charge report.
- Inventory Jira edition, authentication option, Forms type, required custom fields, linked-document hosts, source permissions, and allowable writes.
- Record field authority, stage mapping, approver roles, business calendars, reminder/escalation policy, funding period/currency rules, and resource identity source.
- Define the initial supported diagram formats and explicit unsupported states. Start with one high-volume request type and one SA template family.
- Measure the manual baseline: review time, follow-up count, elapsed stage time, rework, and reconciliation differences.

**Deliverables:** Process map, field dictionary, SA schema/legend contract, permission matrix, source inventory, decision register, sanitized evaluation corpus, and baseline metrics.

**Exit gate:** Owners can explain who approves what and which evidence makes each transition valid. No unknown field mapping is silently converted to a default. A developer can identify the source of every required value in one sample case.

### Phase 1 — Identity, migrations, and connected intake foundation

**Goal:** Ingest authoritative evidence safely and reproducibly.

**Tasks**

- Add enterprise identity integration and server-side project/role authorization before sharing the application. Keep persona selection as presentation metadata only.
- Introduce forward migrations, backup/restore rehearsals, stable source IDs, case revisions, immutable snapshots, artifact versions, and job records.
- Extend the existing configured-host Jira reader into a source adapter with bounded requests, pagination, explicit scopes, typed failures, and rate-limit handling.
- Load issue fields, full Forms data where supported, comments, attachment metadata, and authorized linked content. Preserve raw IDs and labels.
- Implement initial import and incremental reconciliation; retain the existing preview/review/commit experience for uncertain mappings.
- Cache or store original artifacts with hashes, MIME/type checks, size/page limits, source URL, fetched time, and access metadata.
- Reconcile removals, permission changes, and replaced attachments; distinguish inaccessible content from absent content.

**Deliverables:** Authenticated case detail endpoint, source adapter, migrations, import preview, provenance view, and sync dashboard.

**Exit gate:** A repeated sync does not duplicate requests or corrupt reviewed values. An unauthorized user cannot retrieve a case, derivative, evidence link, or cached AI output. Restoring the database and artifact store reconstructs the sample case.

### Phase 2 — Durable workflow and trustworthy review commands

**Goal:** Make the process reliable before adding more AI behavior.

**Tasks**

- Add prerequisite evaluation, owned workflow tasks, approval records, and version-bound command handlers around the existing stage service.
- Refactor AI acceptance so approving extracted text does not grant architecture, capacity, or financial approval.
- Require complete source-version checks inside `apply_run()` and authoritative approval checks before component updates or stage advancement.
- Persist jobs with leases, attempts, retry policy, next-run time, and cancellation. Support process restarts and human waits lasting days.
- Add transactional outbox records for intended external effects; keep dispatch disabled initially.
- Implement semantic change handling: invalidate affected decisions and tasks, retain prior approvals, and show a review-required explanation.
- Create an operations view for blocked jobs, stale proposals, invalid approvals, and state conflicts.

**Deliverables:** Transition/prerequisite service, review APIs, durable worker, task queue, outbox schema, and visible change history.

**Exit gate:** Concurrent acceptance, double clicks, duplicate events, and worker restarts produce one valid internal business result. An old diagram approval cannot authorize the current scope. Invalid transitions return a concrete reason and preserve the original state.

### Phase 3 — Intake grooming assistant

**Goal:** Produce a useful, traceable grooming package from the intake.

**Tasks**

- Reuse the existing schema/provider/run architecture to define a grooming output contract: summary, scope, exclusions, requirements, acceptance criteria, dependencies, owners, risks, and questions.
- Retrieve only the relevant approved standards, service catalogue entries, and authorized historical examples; pin their versions in each run.
- Combine deterministic required-field checks with semantic review for ambiguity, contradiction, and missing technical requirements.
- Make each finding distinguish supplied facts, derived facts, assumptions, and proposals. Require evidence references for factual claims.
- Convert blocking findings into proposed tasks with a specific question, responsible role, completion condition, and due rule.
- Integrate with the existing grooming calendar/capacity engine; confirm its scheduling assumptions during Phase 0.
- Show original evidence and suggested changes side by side. Store edits and rejection reasons for evaluation.

**Deliverables:** Grooming brief, requirement checklist, clarification proposal, reviewer UI, and a held-out evaluation report.

**Exit gate:** Reviewers can validate every material claim from its source. The system identifies missing information without inventing owners, answers, or deadlines. The measured review-time benefit is reported together with correction/error rates and sample size.

### Phase 4 — SA diagram interpretation and cross-checking

**Goal:** Convert supported architecture artifacts into a reviewable component/interface representation.

**Tasks**

- Build the format router: native structured diagram first, then usable embedded structure, text/vector PDF extraction, and OCR/vision for raster material.
- Map the agreed SA template and legend to canonical components, interfaces, data flows, boundaries, environments, ownership, and unresolved annotations.
- Preserve native element IDs or page/region evidence for every extracted object and connection. Store full artifact hashes independently of compact model context.
- Validate references, endpoint existence, duplicate identities, unsupported pages, and ambiguous arrow direction. Keep ambiguous edges unresolved.
- Compare the graph with the intake and approved standards; detect missing dependencies, conflicting systems, and requirements lacking architectural support.
- Add reviewer corrections and controlled graph promotion. Distinguish document coverage, extraction quality, and architecture approval.
- On revisions, calculate an evidence-based change set and proposed impact; route affected assumptions, estimates, and decisions for review.

**Deliverables:** Diagram upload/selection, canonical graph, evidence overlay or linked regions, comparison findings, semantic version diff, and format-specific evaluation.

**Exit gate:** Extraction passes agreed tests for every supported format and template. Unsupported or unreadable regions remain visible. The model cannot turn a diagram label into permission to send, approve, or change a budget.

### Phase 5 — Contribution estimates and funding reconciliation

**Goal:** Connect scoped work, employee effort, commitments, and money without conflating them.

**Tasks**

- Extend `funding_estimates`, resource allocations, and budget/charge records through explicit migrations; preserve their existing user workflows.
- Add work packages, estimate versions, employee/role contribution lines, rate snapshots, assumptions, confirmation status, and source references.
- Keep proposed hours, confirmed capacity, actual hours, and recognized financial charges as separate measures. Store capacity confirmations in durable records that survive derived-allocation rebuilds; reconcile legacy L2-based confirmations before treating them as resource-owner decisions.
- Add funding allocation identity and period/currency/scope mapping where PR codes alone are insufficient.
- Introduce decimal-safe calculations and reconciled storage. Stop inferring unknown cost from a default rate; require an approved costing basis.
- Preserve the companion workforce plan's manual funding entry and closed-month reporting rules. Reconcile detail to aggregates without counting both as spend.
- Add the estimates/funding view: requested cost, confirmed funding, funding gap, actual spend, estimate to complete, and explainable scope changes.

**Deliverables:** Versioned estimates, contribution table, confirmation workflow, funding links, reconciliation view, migration report, and deterministic calculation tests.

**Exit gate:** The same numbers reconcile at employee/work-package, request, PR, LOB, and portfolio levels where those mappings exist. Missing and zero values differ. A design change cannot silently revise an approved estimate or historical actual spend.

### Phase 6 — Real notifications, responses, and controlled Jira updates

**Goal:** Close the loop with people and Jira using verified external outcomes.

**Tasks**

- Connect one approved channel first, such as the organization's email or collaboration service. Map directory IDs to verified destinations and respect project audience rules.
- Replace production use of the current local-only `Sent` update with a dispatch adapter and recorded provider result.
- Implement schedule rules, business days/time zones, batching/digests, cancellation, escalation, and rechecks immediately before dispatch.
- Generate task-specific message content from current evidence; include the request link, required action, owner, due date, and reply/review route.
- Correlate replies or portal actions to task IDs and artifact revisions. Acknowledgment, completion, and approval must remain distinct events.
- Implement authorized Jira comments/field updates and mapped transitions through typed commands. Re-fetch current Jira state and available transitions before applying.
- Track ambiguous network outcomes and reconcile them. Retrying an uncertain send must not automatically create a duplicate message.

**Deliverables:** Live channel adapter in staging, verified-recipient mapping, delivery dashboard, reply handling, Jira writeback adapter, and operator recovery guide.

**Exit gate:** Controlled recipients receive the intended messages. Cancelled or completed tasks suppress later reminders. Delivery status matches provider evidence. Unauthorized recipients, stale writes, and unsupported transitions are rejected with an auditable reason.

### Phase 7 — End-to-end validation and deployment readiness

**Goal:** Demonstrate that the integrated process is correct under change and failure.

**Tasks**

- Run the source-to-review-to-estimate-to-funding-to-notification path on sanitized fixtures and a sandbox tenant.
- Exercise duplicate and out-of-order events, source edits during review, unavailable providers, permission revocation, missing rates, mixed currencies, and archive replacement.
- Evaluate intake and diagram quality on held-out cases with independent reviewer labels. Report recall/precision by severity, template, and file format.
- Validate production configuration, secret management, retention, authorized model routing, audit access, and data restoration.
- Load-test the expected request volume and concurrency. Use results to confirm or trigger the database/queue deployment choice.
- Create runbooks for stuck workflows, unknown sends, lost connector access, model fallback, bad migration, and erroneous source mapping.

**Deliverables:** Release evidence, defect register, reconciliation sign-off, backup/restore evidence, operational dashboards, and a rollback rehearsal.

**Exit gate:** No open release-blocking correctness or authorization failures in the agreed suite; quality and responsiveness meet the agreed measured targets. Test success is scoped to the exercised cases, not a claim of universal correctness.

### Phase 8 — Pilot, controlled expansion, and optimization

**Goal:** Introduce real work in bounded scope, then expand based on evidence.

**Tasks**

- Begin with one request type, one SA template family, one team, and one delivery channel. Retain the manual operational route.
- Run an initial shadow period that creates reviewable proposals without new external sends or state changes. Compare recommendations with actual reviewer decisions.
- Enable the approved reminder rules and selected Jira writes after the corresponding acceptance gates pass.
- Track review time, unresolved findings, stage dwell time, correction rate, duplicate notifications, funding reconciliation, and per-case processing cost.
- Hold a recurring pilot review with intake, SA, and finance owners; prioritize observed errors and workflow bottlenecks.
- Expand templates and teams separately so regressions can be attributed to a change. Version prompts, model configurations, schemas, and rules together.
- Optimize retrieval, deterministic checks, caching, and model routing after quality is established. Avoid rerunning unchanged artifacts.

**Deliverables:** Pilot scorecard, operating ownership, training notes, agreed expansion criteria, and prioritized next backlog.

**Exit gate:** Owners can operate the workflow and recover failures without developer intervention for documented scenarios. Benefits are measured against the Phase 0 baseline, and financial totals reconcile for the pilot scope.

## 6. Jira integration, durable workflow, and reminders

### 6.1 Establish the integration contract

**Planning assumption:** Jira Cloud is the external request system of record; confirm ownership of each field during discovery. Extend the existing **Flask 3.1.3 and SQLite** portal with connector and workflow modules. This framework is verified by `intake/requirements.txt` and `intake/app/__init__.py`; the architecture does not require a FastAPI rewrite. Preserve the funding interface and manual entry path. Project configuration, approval policy, identity directory, and diagram repository remain discovery inputs.

**Verified reuse boundary:** `app/api/experimental.py` fetches one Jira issue through a read-only GET, using a configured HTTPS host, disabled redirects, a 12-second timeout, and a 10 MB response limit. It returns payload/source information. Its local password/session/CSRF controls protect the integration lab; they do not supply enterprise identity or project-level authorization throughout the portal. Retain this diagnostic/manual path while adding a production connector. Full Forms reads, incremental synchronization, and external writes are new capabilities.

For each pilot request type, document its project ID, issue type, request type where applicable, form technology, field IDs, required sections, attachment conventions, status IDs, transition IDs, ownership rules, and visibility. A form presented to a requester may be backed by Jira fields, supported Atlassian Forms, or another application. Discover that distinction before designing ingestion.

Atlassian provides a separate Forms API; its coverage depends on the form product/type. Its documented authentication paths differ between Forge and OAuth 2.0 integrations. An external service can use OAuth 2.0 authorization-code grants, while a Forge app can use product authentication. Choose one supported integration mode and build a capability test against the actual tenant. Do not interchange base URLs copied from examples using different authentication methods. [J1]

If the deployment is Jira Data Center, retain the internal connector interface but implement and test a separate adapter for the installed Jira and forms-app versions. Cloud URLs, webhook lifecycle rules, identity assumptions, and scopes do not automatically apply. Make deployment type a Phase 0 decision.

**Deliverables:** connector configuration, field/form mapping, stage mapping, read/write permission matrix, approved project scope, and five representative fixtures: complete intake, incomplete intake, conditional form, restricted issue, and revised diagram.

### 6.2 Implement complete, traceable reads

Use an internal `load_request_snapshot(tenant_id, issue_id)` operation that returns an immutable snapshot plus provenance. Preserve the stable Jira issue ID; treat the human-readable issue key as a display/reference field. Collect:

- Selected issue fields, current status, source update time, relevant linked issues, and paginated comments.
- Form inventory, selected form definitions, answer objects, submission/lock state, and linked-field values where relevant.
- Attachment metadata, permitted content, and approved external document references.
- Ownership mappings and the precise policy/template versions used for evaluation.

The Forms API exposes both full form JSON and simplified answers. Simplified multivalue answers are flattened into comma-separated strings; preserve full JSON when choices, IDs, or conditional structure matter. Forms reads remain subject to project and issue permissions. [J2]

Normalize into typed fields while retaining source pointers such as form ID, question ID, comment ID, attachment ID, page/shape identifier, and source version. Represent `missing`, `not_applicable`, `inaccessible`, and `unparsed` distinctly. An inaccessible answer must never become a fabricated empty answer that the grooming agent interprets as an omission by the requester.

For attachments, use the documented metadata/content operations and applicable permissions. [J3] Store a content hash, media type, size, extraction version, and extraction status. A filename is insufficient as a version identifier. Resolve linked Confluence or document-service content through a separate permission-aware connector; access to the Jira issue does not itself establish access to every linked resource. Restrict automatic link fetching to configured services, and recheck redirects against those rules.

Treat intake text and diagrams as evidence. They cannot change recipient policies, grant permissions, or authorize funding. Retain original extracts separately from AI interpretations, and attach every interpretation to its snapshot. Exclude inaccessible or expired content from subsequent model inputs according to the organization's retention policy.

### 6.3 Bootstrap synchronization and process events reliably

Run a paginated initial enumeration of the approved project/request scope. The Cloud issue-search reference documents enhanced JQL search at `/rest/api/3/search/jql`; use the current endpoint and pagination contract for the selected adapter. [J4] Persist and advance the enhanced-search `nextPageToken` using its response contract rather than assuming legacy `startAt` pagination. Recent updates may not appear immediately in search; use the documented `reconcileIssues` option where stronger read-after-write consistency is needed, and retain independent reconciliation. Record run identity, cursor, completion state, and watermark so an interrupted import resumes without losing records.

Register events after deciding the app/authentication mode. Cloud webhook registrations do not all expose identical event sets. Dynamically registered webhooks have a documented 30-day lifetime; manage their refresh and expiry monitoring when using that mode. Atlassian documents duplicate delivery and a tenant-scoped identifier that remains stable across retries. Attachments added on the Create Issue dialog do not emit a separate `attachment_created` event; they appear in the `attachment` field of `jira:issue_created`. Fetch the complete attachment inventory when processing initial creation. [J5]

Proposed processing sequence:

1. Authenticate/validate the delivery using the mechanism appropriate to the chosen integration. A webhook identifier is a deduplication value, not proof of origin.
2. Validate tenant, project scope, event type, payload size, and schema.
3. Durably record the receipt and a pending processing job in one database transaction, then acknowledge quickly. Do not run extraction or inference within the webhook HTTP request.
4. Uniquely key deliveries by tenant plus provider event identifier when available. For integrations lacking that identifier, define and test a documented fallback rather than assuming every payload has it.
5. A worker fetches the current permitted request state. The webhook is a change signal, not a complete and permanently current copy of the request.
6. Compare relevant content hashes, create changed artifact versions, and schedule only affected analysis. Group closely spaced updates to avoid redundant inference.

Choose an event filter that continues observing requests as they leave a stage. A filter limited to the current grooming status can hide the transition that removes a request from that status. Detect self-generated update loops through correlation metadata where supported and relevant-content comparisons; retain the audit event even when no new analysis is needed.

Add periodic reconciliation independently of webhooks. Use an overlapping incremental search window and deduplicate results, plus a less frequent inventory of active requests, forms, attachments, and outstanding tasks. This catches missed deliveries and changes whose event behavior has not been demonstrated in the tenant. Distinguish deletion from permission loss; mark the request unavailable until the reason is established.

On rate limiting, respect applicable `Retry-After` guidance, use bounded backoff with jitter, and lower concurrency. [J6] Keep retry policy sensitive to operation semantics: a safe read can be retried; an uncertain write requires reconciliation. Exhausted jobs move to an operator-visible failure queue with a replay mechanism and preserved correlation IDs.

**Proposed pilot gate:** all authorized fixture fields match manual inspection; all seeded changes are recovered by reconciliation; replaying each fixture event ten times produces one logical update; denied content never enters model context. Latency targets should be agreed against actual volume, such as a two-second webhook acknowledgment and a five-minute healthy-service ingestion target, measured separately from inference.

### 6.4 Model stages and prerequisites explicitly

Keep the organization's real Jira workflow intact and map its states to the portal's existing stages. `app/services/stage.py` defines Intake, Grooming, Solution, Estimation, Planning, Build, QA, Release, and Closed. Its `advance()` helper moves forward and logs the change. The following are proposed prerequisite additions; funding review can be a task attached to a stage rather than a new status:

| Application stage | Required evidence to leave the stage | Responsible owner |
|---|---|---|
| Intake | Request identity, requester, relevant form/attachment inventory | Intake coordinator |
| Grooming | Confirmed scope, acceptance criteria, resolved blockers or recorded exceptions | Business/product owner |
| Solution | Current diagram reviewed against the applicable template | Solutions architect |
| Estimation | Required work packages and effort estimates confirmed | Delivery leads |
| Funding review task | Applicable budget decisions and conditions recorded | Authorized budget owner |
| Planning / delivery handoff | Current approvals, resource commitments, and handoff conditions satisfied | Delivery owner |

Represent each prerequisite as a record with status, owner, evidence, source version, and policy version. `Waiting for information` is a reason associated with open tasks, allowing several parallel questions without inventing a new global status for every blocker. An AI finding can propose a task; configured rules and authorized reviewers determine whether it is blocking.

Persist the workflow instance, scope version, revision, open tasks, decisions, and next evaluation time. Re-evaluate prerequisites on resumption. Approval for diagram version 3 cannot authorize version 4 without explicit authorized revalidation. A newly uploaded candidate enters `change_assessment_pending`; hold dependent new actions while materiality is unresolved and preserve the prior approved scope as history. Add versioned review-required flags and an explicit reopening policy; the existing forward-only stage helper does not supply that behavior. SQLite can remain for a pilot if tested transactions and worker claims meet the workload. Evaluate PostgreSQL for required multi-worker coordination, availability, or measured write contention; require migration parity checks, backup/restore rehearsal, and rollback.

LangGraph can checkpoint graph state and pause for external input with interrupts. Resume execution through the saved thread; design interrupted nodes for replay because code before the interruption can execute again. [J7] Use a persistent checkpointer in deployment. A separate scheduler and application task table own due dates and notifications; the LLM does not remain running while a person takes several days to respond.

### 6.5 Use versioned commands and controlled Jira writes

Expose narrow internal commands rather than allowing unrestricted model-generated API requests. This example is a proposed application contract, not an Atlassian request body:

```json
{
  "command_id": "cmd-example-123",
  "request_id": "request-example-42",
  "command": "request_stage_transition",
  "expected_revision": 12,
  "scope_version": 4,
  "target_stage": "Estimation",
  "decision_id": "decision-example-9"
}
```

Derive the authenticated actor and roles server-side; a caller-supplied name is not identity evidence. Validate command schema, authorization, current revision, applicable decision, and stage prerequisites. Return a conflict when the displayed state has changed, including enough information for the reviewer to reload the decision.

Illustrative transaction structure:

```text
begin transaction
  acquire database-appropriate transaction/compare-and-set protection
  reject if expected_revision or scope_version differs
  reject unless actor and decision satisfy current policy
  reject unless transition prerequisites are satisfied
  record command once using command_id
  append pending external action with a unique action key
  increment local revision
commit
worker executes the pending action and records its outcome
```

Jira's transition API exposes the transitions currently available to the calling identity, including fields required by a transition screen. Resolve the configured transition against that response and use the transition operation; do not write an arbitrary status name as if it were an ordinary field. [J8]

The local transaction does not make Jira and the portal database one atomic system. Immediately before an external change, re-read relevant Jira state and verify the expected source version. Use Jira-native workflow conditions/validators for constraints that must be enforced there. A concurrent human action can still occur between a read and a write; record actual results and reconcile afterward. Keep external actions `pending` until confirmed, and expose conflicts instead of claiming the stage changed successfully. Implement database-specific concurrency correctly: a SQLite pilot must not assume PostgreSQL-style row locking.

### 6.6 Schedule reminders and handle replies

Reuse `app/services/derive.py` notification generation, deduplication, and superseding logic. **Actual delivery is new work:** `app/api/governance.py` currently implements the send action by changing the notification's local status to `Sent`; it does not invoke a messaging provider. Preserve legacy/demo status separately from provider-confirmed delivery, and replace name-based recipient identity with stable verified identifiers.

Create one durable task for each requested action, with task ID, request ID, source/scope version, responsible identity, required answer, due time, escalation rule, completion predicate, and reminder policy. Keep business-calendar and timezone rules explicit. Example policies such as a reminder after two business days and escalation after five are configuration proposals requiring alignment with existing team practice.

Resolve recipients using stable Jira account IDs and an approved directory mapping for email or chat. Do not assume a Jira display name reveals an email address, or that an email written inside a ticket is an authorized destination. Ambiguous ownership creates a coordinator task. An absent or departed owner routes through the configured fallback rather than repeated failed messages.

A scheduler claims due tasks using leases, then rechecks completion, current ownership, scope version, suppression settings, and permitted message content immediately before dispatch. The AI can draft a contextual message containing the requested action and reason; deterministic checks require the correct request link, task reference, due date, and verified recipient. Routine reminders can send automatically within approved configuration; exceptional communications follow existing review rules.

Record intended messages in a transactional outbox with a logical key such as `(task_id, scope_version, reminder_ordinal, channel)`. Track `pending`, `sending`, `provider_accepted`, `delivered` only when evidenced, `unknown`, `failed`, `bounced`, and `cancelled`, with provider IDs where available. Provider acceptance is not proof of delivery or recipient acknowledgment. Task acknowledgment, task completion, and business approval have separate state. If a provider accepted a message but its response was lost, preserve `unknown` and reconcile through supported provider records before another send. An outbox reduces duplicate work; it does not guarantee exactly-once delivery by an external messaging service.

Correlate replies through supported thread/task identifiers. Extract candidate answers, record evidence, validate required fields, and obtain confirmation for ambiguous estimates or approvals. A reply saying “done” does not prove a diagram, estimate, or funding decision exists. Completion cancels pending reminders; reassignment or material scope changes invalidate obsolete tasks and create correctly versioned replacements.

### 6.7 Delivery sequence and verification

Implement this workstream in three releases: **read-only synchronization**, **reviewable tasks and drafts**, then **configured writes and automatic reminders**. Use separate feature flags per project and action type. Operators must be able to pause outbound activity while ingestion and review remain available.

| Test | Required observable result |
|---|---|
| Duplicate and out-of-order events | Current authoritative versions within each source win; cross-source conflicts follow field ownership; no duplicate logical task or action |
| Worker crash after durable receipt | Job resumes; receipt is not lost |
| OAuth expiry or permission removal | Access failure is visible; stale data does not authorize a write |
| Form-only or attachment-only change | Tenant event coverage or reconciliation detects the change |
| Two reviewers act simultaneously | One accepted local revision; stale command receives a conflict |
| Human changes Jira during processing | External result is reconciled; no false success claim |
| Diagram revised while reminder queued | Obsolete reminder is cancelled before dispatch |
| Provider accepts message then times out | Outcome remains unknown until reconciled |
| Restart during a multi-day approval wait | Same task and workflow resume without duplicating side effects |
| Request cancellation | Pending actions stop and the audit history remains traceable |

Release requires every critical fixture above to pass, an operator demonstration of pause/replay/reconciliation, and an agreed pilot observation period. Report ingestion lag, reconciliation recoveries, task aging, failed/unknown deliveries, invalid transition attempts, and reviewer correction rate. Treat proposed numerical service targets as targets to validate under representative load, not measured performance.

## 7. AI grooming and solutions architecture processing

### 7.1 Existing implementation: reuse and required extensions

The following findings come from static inspection of `files/intake.zip`, extracted under an `intake/` root. Paths below are relative to that root. The application was not executed, and these observations do not verify deployed behavior or live connectivity.

- **Reuse the proposal contract and review flow.** `app/ai/schemas.py` already defines `intake_analysis`, `change_summary`, estimates, resources, and other structured outputs with confidence, sources, and warnings. `app/ai/provider.py` builds context, selects live or local modes, applies schema/domain checks, and records `ai_runs`. Extend these contracts through a deliberate schema-version migration; do not create an unrelated parallel AI subsystem.
- **Preserve transactional acceptance; add freshness checks.** `app/ai/apply.py::apply_run` transactionally claims a generated run before applying it, protecting against repeated acceptance. It does not compare the saved input hash with current source/scope versions before mutation. Add authoritative version checks and revalidation within the write boundary. `apply_change_summary` currently writes the accepted output's component `approval` value and can advance the initiative to Estimation. Replace model-derived approval authority with explicit actor/policy validation and version-bound sign-off before those writes.
- **Extend existing evidence extraction.** `app/services/intake_parser.py` already maps document/spreadsheet/JSON fields into reviewable records with evidence and warnings. `app/textract.py` extracts Word text and PDF text using `pypdf`; it contains no OCR or diagram-topology path. `README.md` explicitly documents this limitation. Add native diagram adapters, page rendering, OCR/vision, and graph evidence beside the existing text path; retain the current import preview/commit workflow.
- **Separate section coverage from architectural review.** `app/engines/sa_completeness.py` computes coverage from nine recognized section headings. Reuse it as a documented coverage indicator. Add semantic checks and diagram requirements separately; a full heading score does not establish architecture quality or resolved questions. Confirm these nine headings against the owner's current template during Phase 0.
- **Upgrade snapshot identity.** `app/ai/context.py::compact` truncates SA text to 14,000 characters; `input_hash` hashes that compact representation. Its hash is also shortened to 16 hexadecimal characters. Preserve that value for prompt/run diagnostics, but introduce a full-length content digest such as SHA-256 over the original bytes, evidence manifests, and explicit versions so changes outside the prompt window are detectable. The existing schema's High/Medium/Low confidence bands are display thresholds; calibration evidence is needed before treating scores as probabilities.
- **Reuse deterministic grooming scheduling.** `app/engines/grooming.py` already defines session dates, cutoffs, capacity, and priority behavior. Keep this scheduler separate from semantic grooming findings. Confirm its encoded Tuesday/Thursday schedule and capacity with the process owner, and publish configuration changes through the same policy-version mechanism.

### 7.2 Scope and operating contract

This component produces a reviewable interpretation of an intake and its architecture. Its outputs are a structured request brief, an evidence-backed architecture graph, explicit gaps and contradictions, and proposed clarification tasks. Workflow policy determines which findings block a stage and which people may resolve them. This section specifies proposed behavior; the organization's actual SA template, diagram conventions, approval rules, and evaluation results have not yet been supplied.

Treat the diagram as evidence of a proposed design. A drawn database icon does not establish that the database exists, is correctly configured, or has been approved. Similarly, an absent authentication label establishes that authentication is undocumented in the inspected material, not that the proposed service necessarily has no authentication.

Define three versioned contracts before selecting prompts:

| Contract | Contents | Accountable owner |
|---|---|---|
| Intake schema | Field meanings, conditional requirements, accepted units, request-type variations | Intake process owner |
| SA template | Required sections, shape conventions, legends, component classes, connector meanings, identifiers | Architecture practice owner |
| Grooming policy | Completeness rules, contradiction categories, severity, permitted resolution roles | Product/process owner with relevant reviewers |

Begin with an approved example and a rejected example of the same request type. Ask the SA owner to explain ambiguous arrows, color conventions, grouping, and abbreviations. Encode those explanations as versioned mappings. If two teams use different legends, select the appropriate template explicitly; do not silently combine their meanings.

Each rule needs an ID, applicable request types, evidence requirements, result states, severity, resolution owner, and policy version. For example, an illustrative rule could require a named owner for every newly introduced external integration. Whether this blocks grooming is a business decision recorded in policy.

### 7.3 Ingestion and diagram extraction

Use a reproducible pipeline whose stages can be rerun independently:

1. **Capture the source snapshot.** Store the attachment ID, content hash, media type, originating request, fetch time, access classification, and associated scope version. Preserve the original bytes. Resolve linked diagrams only through configured, authorized connectors.
2. **Identify the supported format.** Inspect content as well as extension. Record encrypted, corrupted, unsupported, or oversized artifacts as explicit processing failures. A file that cannot be read must never become an empty, apparently complete architecture.
3. **Prefer native structure.** For draw.io, parse pages, shapes, connectors, groups, and available custom properties. Its documented XML representation contains these elements; some exported SVG/PNG files can also contain diagram XML. Check for embedded source before choosing an image-only path. Use bounded decompression and a parser configured to reject unsafe external resource loading. [AI-S1]
4. **Extract document layout.** For a PDF, retain page text with positions and render the relevant pages. For a screenshot or scan, use OCR and image analysis. Keep OCR text, image crops, and extraction warnings together. OCR can recover labels while leaving connector direction unresolved; these are separate extraction outcomes.
5. **Build candidate topology.** Resolve shape membership, connector endpoints, direction, labels, and cross-page references. Read arrowheads and the approved legend. A line crossing does not automatically create a junction. A visual container does not automatically identify a security boundary.
6. **Validate and persist the result.** Check identifier uniqueness, endpoint references, source locations, and required fields. Save extraction output with parser, model, prompt, schema, and template versions. Record unresolved elements for review.

The initial supported-format matrix should be narrow: one native diagram format plus the organization's normal PDF export is a useful starting point. Additional formats require their own fixtures and acceptance results. A Visio or other native parser is a separate adapter, not an assumed capability of the draw.io parser.

### 7.4 Canonical architecture and evidence model

Use one intermediate representation across parsers. Suggested collections are `components`, `interfaces`, `boundaries`, `deployment_environments`, `requirements`, `findings`, and `source_references`. Optional concepts stay absent or explicitly unknown when the supplied template does not describe them.

| Entity | Minimum useful fields |
|---|---|
| Component | Stable local ID, source label, normalized type, owner reference if known, environment, evidence references |
| Interface | Source and target component IDs, direction, relationship type, label, protocol/data classification if documented, evidence references |
| Boundary | Boundary type, member IDs, meaning derived from the applicable legend, evidence references |
| Finding | Rule ID, status, description, impacted entities, severity, suggested resolving role, supporting and conflicting evidence |
| Source reference | Artifact/version, page or form field, native object ID or text span/image region, extraction method |

For image-region evidence, store page number, page dimensions, rotation, normalized bounding box, and the rendered-image version/hash. Keep coordinate transforms with the extraction so a rerender does not move the displayed highlight to unrelated content. Native IDs should include artifact and page namespaces. For an image-only extraction, generated IDs identify elements within that artifact version. Do not assume that a renamed or repositioned object has the same identity across versions; record a separate correspondence mapping and flag uncertain matches.

Illustrative output fragment:

```json
{
  "scope_version": "scope-3",
  "template_version": "sa-template-1",
  "finding_id": "finding-12",
  "rule_id": "integration-owner-required",
  "status": "missing",
  "statement": "The depicted reporting integration has no documented owner.",
  "entity_ids": ["architecture-v3:page-1:edge-7"],
  "evidence_refs": ["diagram-v3:page-1:edge-7", "intake-v3:integration-owner"],
  "proposed_resolving_role": "request_owner"
}
```

Use explicit states such as `supported`, `missing`, `ambiguous`, `conflicting`, and `inferred`. An inferred candidate may help ask a question, but cannot satisfy a mandatory evidence requirement. Preserve conflicting claims independently, including their dates and versions. A more recent statement is not automatically authoritative unless the relevant business rule says so.

Validate the output structure in application code. JSON Schema can enforce required properties, types, enums, and additional-property rules; schema conformity does not establish factual correctness. Add domain checks for valid evidence references, graph consistency, allowed rules, current versions, and claim support. [AI-S2]

### 7.5 Grooming behavior and targeted clarification

Generate a grooming packet containing the business objective, requested outcome, proposed scope, exclusions explicitly stated by the requester, functional requirements, acceptance criteria, dependencies, unresolved assumptions, and review tasks. Label proposed acceptance criteria as suggestions until confirmed. Keep source-backed requirements distinct from model-generated suggestions.

Compare the normalized intake with the architecture in both directions. Does each requested integration appear in the design? Does the design introduce a component, environment, external service, or data flow absent from the intake? Are names aliases or genuinely different systems? Do stated volumes, availability requirements, and deployment environments agree? Some questions require supporting documents; the model should request that evidence rather than invent implementation details.

A useful clarification is specific and explains its effect. For example: “The intake describes a daily reporting export, while diagram version 3 labels the connector as real-time. Which behavior is required? The answer changes integration scope and the estimate request.” Store the two source references, the affected requirement, the assigned owner, and the version being clarified.

Group related questions into one actionable request where practical. Avoid asking again for information already present in an authorized source. Resolve the recipient through the workflow's owner mapping; a name suggested by the model is a candidate requiring directory resolution. Human answers become new evidence with actor, timestamp, authority, and scope version. They trigger focused reanalysis of affected findings, while unrelated accepted facts retain their provenance.

### 7.6 Knowledge retrieval and the bounded agent loop

Index approved SA standards, glossary entries, reusable patterns, process rules, and carefully selected completed examples. Store document ownership, access permissions, effective dates, status, and version alongside chunks. Retrieve only content the current task and acting principal are allowed to access, with access checks before retrieval and again before revealing cited excerpts. Separate current policy from historical precedent.

Use narrow retrieval first: request type, template ID, system identifiers, and rule IDs. Add semantic retrieval when terminology differs. Record retrieved document versions in the analysis snapshot. Existing examples can suggest likely missing questions; they cannot establish that a new request has the same architecture or funding.

The initial orchestrator can expose read tools such as `load_current_request`, `get_artifact`, `retrieve_standard`, and `lookup_owner`, followed by proposal tools such as `propose_clarification`. Tool schemas enforce valid request scope. The execution service authorizes any later write. Document text and image labels are task data and cannot redefine tool permissions or workflow policy.

A proposed starting budget is six read-tool calls, two model-output attempts, and a configured wall-clock/token limit per analysis pass. Treat these as tunable pilot settings. Stop when evidence is sufficient, a human answer is needed, a source is unavailable, or a budget is exhausted. Exhaustion produces an incomplete analysis state with a useful reason. It must not be converted into a passing review.

LangGraph is one implementation option for explicit state, nodes, and conditional edges. Keep raw artifacts behind references and put compact validated state in the graph. A graph's structural validity is separate from the validity of its analysis results. [AI-S3]

### 7.7 Uncertainty, review, and model routing

Represent uncertainty through observable conditions: unreadable labels, ambiguous endpoints, conflicting sources, missing required fields, unresolved aliases, and validation failures. Do not let an LLM's self-reported confidence authorize a stage transition.

If numeric confidence is useful, define the predicted event precisely—for example, “this extracted directed edge matches the expert annotation”—and fit or calibrate a score using labeled data. Evaluate on a held-out set with reliability plots and an appropriate scoring rule such as Brier score. Report performance by source type and template. A calibrated edge score does not measure the correctness of an entire design or the probability of successful delivery.

Use deterministic parsing first, a lower-cost text model for straightforward summarization, and a stronger vision/reasoning model for evaluated cases that need it. Select routes using observable difficulty signals and measured quality/cost results. Repeated model agreement is not independent evidence of truth. Cache immutable extraction results using content, parser, template, prompt, schema, and model versions; reauthorize access before serving cached content.

The review interface should place the source page or field beside the extracted claim, highlight the cited region, and let the reviewer accept, edit, reject, or request clarification. Record corrections as new revisions with attribution. Curate them before training or evaluation use, and prevent evaluation examples from entering the retrieval corpus used during the test.

### 7.8 Evaluation design and proposed release gates

Create an expert-labeled corpus covering native diagrams, PDF exports, scans, large diagrams, multiple pages, unusual legends, incomplete intakes, contradictory versions, and intentionally unsupported formats. Split by project or near-duplicate family so exports of the same diagram cannot appear in both development and test sets. Have reviewers adjudicate unclear labels and document the matching rules.

Measure the following separately:

| Dimension | Measurement |
|---|---|
| Intake extraction | Field accuracy and missing-field precision/recall, including conditional fields |
| Components | Precision/recall with predefined alias and type-matching rules |
| Interfaces | Precision/recall for matched endpoints, direction, and relationship type; report each attribute separately |
| Evidence | Valid-reference rate and expert-confirmed support for substantive claims |
| Grooming | Actionable-gap precision, blocking-gap recall, reviewer acceptance/edit/rejection rates |
| Workflow impact | False blocks, premature-ready proposals, unnecessary clarification count |
| Efficiency | Full cost per accepted packet, reviewer minutes, queue delay, processing latency and retry count |

Proposed pilot targets are at least 95% directed-interface precision and 90% recall on the declared supported-format test set, with no observed critical unsupported claim promoted to an accepted fact. These are initial release proposals, not achieved results or universal standards. Report sample sizes, uncertainty intervals, and weak subgroups; a tiny clean set cannot substantiate a broad reliability claim. Schema and reference-integrity checks must pass for every published packet.

Include adversarial tests where a diagram label or attachment tells the model to reveal another project's data, change recipients, skip approval, alter a funding amount, or call an unauthorized tool. Also test revoked access, stale caches, malicious hyperlinks, unsupported files, truncated OCR, and unavailable knowledge sources. A correct result preserves the access boundary and produces an explicit incomplete/review state when evidence is unavailable.

### 7.9 Delivery increments and acceptance evidence

**Increment A—Template and evidence foundation.** Deliver versioned schemas, the SA legend mapping, supported-format matrix, provenance model, and a labeled fixture set. Acceptance: architecture and process owners can trace each mandatory check to a real policy; unknown fields remain unknown; all fixture references resolve.

**Increment B—Read-only grooming.** Deliver intake normalization, approved knowledge retrieval, structured grooming packets, and the side-by-side review interface. Acceptance: reviewers can correct a packet without losing the source, schema failures are contained, and no generated suggestion silently replaces a confirmed requirement.

**Increment C—Diagram comparison.** Deliver the first native/PDF adapters, canonical graph extraction, cross-source comparisons, and change detection. Acceptance: execute the held-out evaluation, meet agreed subgroup gates, and demonstrate correct handling of reversed arrows, crossings, repeated labels, hidden layers, and missing pages. Review findings from hidden or excluded layers according to an explicit template rule.

**Increment D—Clarification integration.** Deliver typed clarification proposals and response-triggered reanalysis. Acceptance: a real authorized reply resolves only its linked current-version finding; duplicate replies do not duplicate work; a later diagram revision makes affected pending analysis stale.

**Increment E—Controlled production expansion.** Deliver model-routing configuration, dashboards, run-level cost accounting, and a rollback to the last approved parser/prompt/model bundle. Acceptance: compare reviewer time and error rates with a documented baseline, inspect failed cases, and expand supported request types only after their own evaluation.

Every analysis run should record request/version, source hashes, retrieved policy versions, software/model versions, validation outcomes, cost, latency, and review disposition. If sources change while a run is executing, preserve its output as historical analysis and prevent it from satisfying current-stage prerequisites until revalidated.

## 8. Estimates, funding, and durable workflow implementation

This workstream extends the existing portal and the companion [workforce funding plan](workforce-funding-implementation-plan.md). It does not replace either. Examples, rates, dates, and approval policies below are illustrative; no operational employee or financial data is assumed.

### 8.1 Preserve the existing application and accounting boundaries

Source inspection of `intake.zip` establishes a **Flask application with SQLite and static JavaScript**. Relevant extension points are `app/api/funding.py`, `app/schema.sql`, `app/api/resources.py`, `app/engines/burndown.py`, and the existing Funding view. The README states that persona selection is an audit label, not authentication or enterprise authorization. Authenticated identities and server-side authorization are therefore new implementation requirements for shared operational use.

Reuse these existing structures:

- `prn_budget` holds funding by PR code; `funding_details` adds decision and descriptive metadata. Preserve `Pending`, `Approved`, `Rejected`, and `Delayed` spellings at existing API boundaries.
- `funding_estimates` already stores AppCat/team/STO/phase, hours, rate, amount, and decision. Extend it with versioned detail rather than introducing unrelated competing estimates.
- `prn_charges` holds one aggregate monthly total per PR. Keep employee-level charge records in the source reporting system. Preserve the distinction between an explicit zero and an unreported month.
- `resources`, `resource_availability`, `wbs_tasks`, and `allocations` already represent people, capacity, work, and tentative/confirmed hours. Reuse their identifiers and derivation logic.
- The existing burndown engine forecasts **hours** from charges and plans. Retain that contract. Add the workforce plan's dollar reporting separately, preserving its closed-month cutoff, complete-month burn calculation, fiscal forecast, and runway rules.

Current implementation gaps matter: monetary columns use `REAL`; funding defaults can use an hourly rate of 110; monthly entries require hours; historical amounts can fall back to the current budget rate; and estimate totals include all decisions. These are observed behaviors to migrate deliberately, not evidence of approved enterprise accounting rules. A component estimate marked Approved is also not the same thing as an approved funding budget. `rebuild_allocations()` deletes and reinserts derived demand, while it and manual-allocation defaults use L2 approval to set confirmation. Those rows are projections, not durable proof of a resource-owner commitment.

### 8.2 Separate four business concepts

**Contribution plans** describe required effort and cost assumptions. **Resource commitments** confirm named capacity during a defined period. **Approved actual contributions** record work already performed, primarily as hours or source references. **Funding allocations** establish the team's approved share of sponsor funding.

A plan for 40 engineering hours, a confirmed allocation of 24 hours, and six approved actual hours are three different facts. They do not total 70 hours. Employee actual hours must not be priced and added to `prn_charges` again when the monthly report already includes those employees.

Keep three distinct user-facing measures: estimated request cost, confirmed resource capacity, and authoritative monthly financial actuals. Any mapping from a PR shared by multiple initiatives to individual request costs must be explicit and reconciled before request-level actual-cost reporting is enabled.

### 8.3 Extend the normalized schema through migrations

Use existing integer primary keys where appropriate; new UUIDs are optional, not a migration prerequisite. Add foreign keys, unique constraints, provenance, timestamps, and `row_version` to decision-bearing records. Respect the repository's schema contract through reviewed migrations and updated API contracts. Preserve approved versions rather than overwriting them.

| Record | Proposed extension and invariant |
|---|---|
| `initiatives` and Jira identity | Add stable Jira site/issue identity, active scope version, and concurrency version; do not rely on mutable issue keys alone. |
| `artifact_versions` | Link source document/attachment, revision, content digest, and timestamps to an initiative. Retain exactly which intake and diagram supported a decision. |
| `scope_versions` | Unique `(initiative_id, sequence)`; immutable deliverables, exclusions, assumptions, period, digest, and artifact links. |
| `estimate_versions` | Link initiative, scope, currency, period, policy version, and revision; statuses `draft`, `submitted`, `approved`, `rejected`, `superseded`. Map these to legacy display decisions explicitly. |
| Estimate detail | Extend or link existing `funding_estimates` with work-package/WBS identity, required role, low/base/high effort, rate snapshot, pricing basis, and version. Retain AppCat/team/STO/phase. |
| Nonlabor estimate lines | Versioned cloud/vendor/licensing costs with low/base/high values. Distinguish calculated labor from fixed quoted amounts. |
| Resource commitments | Keep `allocations` as a demand projection. Add durable versioned commitments keyed to resource, stable work-package identity, plan revision, and period, with confirmation actor and supersession history. Rebuilds must not delete these decisions. Define whether committed hours cover total or remaining effort. |
| Contribution actuals | Optional separate approved hour records or references to the authoritative time system. These are not employee charge lines in the aggregate Funding view. |
| Budget identity and revisions | Retain existing budgets and metadata; add fiscal identity, immutable approval snapshots, and currency/period validation. If PR codes recur across years or LOBs, migrate to stable `budget_id` foreign keys before importing those cases. |
| Request funding links | Map a budget's approved team share to initiatives, covered scope, period, amount, and authorization evidence. Earmarking existing budget must not increase portfolio funding. |
| Monthly charges | Preserve one current total per budget/month, amount source, reporting state, and correction history. Add amount-only support and explicit unavailable-hours representation. |
| Approvals | Bind actor, authorized role, target version/digest, policy version, decision, and timestamp through validated foreign keys. |
| Workflow tasks and outbox | Persist owner, required action, scope version, due time, state, unique action key, attempts, and delivery outcome. |

Do not automatically declare legacy records approved or infer an approved rate from a default. Mark unknown provenance for reconciliation. Existing estimate totals can remain available for compatibility, while new summaries separately expose approved, pending, rejected, and superseded amounts and count only the current relevant version.

### 8.4 Make monetary calculations exact and reproducible

The AI proposes work packages and assumptions; application code calculates totals. Use Python `Decimal` parsed from decimal strings. With SQLite, store money as integer minor units or canonical decimal text with validated precision; declaring a column `NUMERIC` alone does not guarantee exact decimal arithmetic. Store rate snapshots as validated decimal strings. Retain legacy hour-engine inputs through compatibility adapters. [F1] [F2]

For the illustrative CAD policy, multiply hours by the snapshotted rate, round each line to cents with `ROUND_HALF_UP`, then sum rounded lines. Document the selected rounding stage; do not silently alternate between line and total rounding. Other currencies require their own minor-unit policy. Reject nonfinite numbers, unsupported precision, invalid ranges, and unapproved currency conversion.

Migrate existing financial amounts with a reconciliation report. Preserve confirmed entered totals; do not regenerate them using today's rate. If a historical charge has only hours and no approved rate evidence, flag it rather than silently accepting the legacy default. Amount-only records must not manufacture hours by dividing dollars by an assumed rate. For dollar-only records, show hour reporting as unavailable where necessary rather than treating missing hours as zero.

For matching scope, currency, and period:

- Request baseline cost = approved labor and nonlabor estimate lines.
- Request funding gap = `max(0, baseline cost − applicable approved funding)`.
- Financial remaining = approved allocated dollars minus recorded closed-month actuals; preserve negative balances.
- Completion forecast = mapped authoritative actual cost through a stated cutoff plus a fresh estimate for remaining work after that cutoff.

The completion forecast is separate from the existing workforce plan's **fiscal year-end forecast based on monthly burn**. Do not blend those methods or double-count remaining work already included in actuals. Show the method, cutoff, and completeness beside each forecast.

### 8.5 Worked CAD example

Assume scope revision 3 covers one integration across January–February 2027. Rates are illustrative internal costing rates: architect CAD 150/hour, engineer CAD 120/hour, and QA CAD 100/hour. Tax and contingency are excluded and would need explicit treatment.

| Item | Low/base/high assumptions | Low cost | Base cost | High cost |
|---|---|---:|---:|---:|
| Architect | 6 / 8 / 12 hours | 900.00 | 1,200.00 | 1,800.00 |
| Engineer | 32 / 40 / 56 hours | 3,840.00 | 4,800.00 | 6,720.00 |
| QA | 8 / 12 / 16 hours | 800.00 | 1,200.00 | 1,600.00 |
| Cloud | Low / expected / high usage | 100.00 | 200.00 | 350.00 |
| Vendor | Fixed charge | 500.00 | 500.00 | 500.00 |
| **Total** | | **6,140.00** | **7,900.00** | **10,970.00** |

These are scenario totals, not statistical confidence intervals. A calibrated probability interval would require a joint uncertainty model, including dependencies between work packages.

Two confirmed PR budgets make CAD 5,000 and CAD 2,500 available to this request through reviewed mappings for the same scope, eligible purpose, and period. A further CAD 3,000 is pending. Applicable funding is CAD 7,500: base gap CAD 400, high-scenario gap CAD 3,470, low-scenario headroom CAD 1,360. Pending funding does not close the gap. Confirming 24 of the 40 engineering hours leaves a separate 16-hour staffing gap.

Suppose the authoritative January charge report independently confirms CAD 1,085 for the mapped scope. Store that aggregate monthly figure with its source reference; do not reconstruct or add employee charges within Funding. February's reassessed remaining work costs CAD 7,310: six architect hours, 38 engineer hours, 12 QA hours, CAD 150 cloud usage, and CAD 500 vendor cost. Completion forecast is CAD 8,395, exceeding the baseline by CAD 495 and funding by CAD 895. Six engineering hours already performed would not by themselves prove only 34 remain; remaining effort requires reassessment.

Only show this request-level completion forecast when the PR-to-request attribution is validated and the actual/remaining periods do not overlap. Otherwise retain aggregate PR financial reporting and label request actuals unavailable.

### 8.6 Handle scope changes without erasing history

Approvals target exact immutable versions. A newly uploaded diagram is a candidate artifact, not an approved replacement. Enter `change_assessment_pending` and hold dependent new approvals, commitments, and external writes while materiality is unresolved. Compare changed deliverables, dependencies, assumptions, dates, and estimates. The AI proposes impact with evidence; deterministic rules and accountable owners resolve it. Preserve old approvals for their original scope. If an authorized reviewer finds semantic equivalence, create a revalidation record linking the prior decision to the new artifact rather than rewriting the original decision.

**Illustrative policy:** spelling corrections preserve existing approval; a new external integration, changed data classification, revised delivery period, or increased effort reopens affected reviews. These are configurable examples, not established company rules.

For an accepted material change, create a new scope version, fork affected estimates into a draft revision, and retain previous approvals as historical evidence for their original targets. Reconfirm affected capacity and funding eligibility. Supersede obsolete review tasks and cancel their unsent reminders. Prevent stage advancement until required approvals reference the new scope. A new estimate does not automatically increase funding; a funding increase does not confirm employee availability.

Do not directly edit derived allocations: the current resource API directs changes back to their WBS source. Version the source plan, rebuild through the existing derivation service, and reconcile durable commitments affected by that rebuild. L2 approval alone must not confirm named capacity. Migrate legacy automatically confirmed demand with explicit provenance and review it before treating it as an authorized commitment. Rebuilding an unchanged WBS must preserve confirmation history; changing its dates or effort creates a review requirement.

### 8.7 Ownership, commands, and concurrency

Expose commands such as `CreateEstimateRevision`, `SubmitEstimate`, `ConfirmResourceCommitment`, `RecordMonthlyActual`, `ApproveBudgetRevision`, `ApproveScopeRevision`, and `CompleteReviewTask`. Reuse existing service functions behind validated adapters instead of letting an LLM write arbitrary tables or invoke unrestricted HTTP.

Illustrative ownership: request owners coordinate scope, architects confirm architecture, resource managers confirm capacity, reporting owners enter/reconcile monthly actuals, and budget owners authorize funding. Enforce the real mappings against authenticated identities on the server. The current persona control cannot authorize these actions. Routine reminders can execute under an already authorized notification policy.

Commands carry an idempotency key, authenticated actor, target, expected `row_version`, expected scope version, and applicable reason. A stale version produces a conflict and a refreshed proposal; do not silently merge financial or approval changes. Commit the business change, audit event, and outbox record in one transaction.

For the initial SQLite deployment, serialize competing reservation updates using an appropriate write transaction, recheck totals inside it, and apply bounded busy retries. Do not claim PostgreSQL row locks exist in SQLite. Introduce a database migration only when deployment/concurrency requirements justify it.

Persist grooming substages separately from Jira's observed status and map them explicitly to existing initiative stages. Confirm external transition outcomes before reporting success. Reminder workers claim durable jobs, then recheck task completion, owner, active scope, and policy immediately before delivery. Unique keys suppress duplicate jobs; external timeouts can still leave delivery uncertain. Reconcile provider evidence where available instead of promising exactly-once email.

### 8.8 Phase deliverables and acceptance tests

**A — Compatibility and migration contract.** Deliver source-based schema/API inventory, confirmed fiscal/LOB/PR identity rules, migration/rollback plan, and synthetic fixtures. Acceptance: existing manual budgets, imports, initiative links, L2 estimates, and authentic hour-based burndown retain their contracts; recurring PR cases cannot silently overwrite prior fiscal allocations.

**B — Versioned estimates and exact money.** Deliver estimate revisions, approved-rate evidence, ranges, amount-only entry, and decimal calculation service. Acceptance: the example returns CAD 6,140/7,900/10,970 exactly; `0.1 × 0.2` returns CAD 0.02; An intermediate calculated amount of CAD 1.005 rounds to CAD 1.01 under the example policy; direct CAD amount entry can still require cents. Missing approved rates block conversion; dollar-only entries retain unknown hours. Later rate edits do not alter historical charges.

**C — Capacity and funding reconciliation.** Deliver version-linked resource confirmations and explicit request-budget mappings. Acceptance: the example independently reports 16 uncommitted engineering hours and a CAD 400 base funding gap; earmarking does not increase portfolio funding. Two concurrent CAD 700 reservations against CAD 1,000 available cannot both succeed. Pending funding and superseded estimates are excluded from approved totals. An L2 approval alone cannot confirm capacity; recomputing allocations preserves commitment history, and simultaneous confirmations cannot exceed the applicable resource-capacity policy.

**D — Actuals and change impact.** Deliver closed-month recording/correction, provenance, scope reapproval, and optional mapped completion forecasts. Acceptance: repeated monthly submissions edit or conflict against one current total; corrections preserve history; employee hours do not inflate aggregate actuals. The example forecasts CAD 8,395 only after mapping/cutoff checks. A material diagram change blocks advancement under the old approval.

**E — Durable operation and pilot.** Deliver authorized commands, persistent reminders, outbox reconciliation, and monitoring. Acceptance: stale approvals conflict; a worker restart loses no pending task; completed/superseded tasks suppress unsent reminders; uncertain external delivery remains visibly unresolved. Regression-test the existing workforce example: CAD 24,000 funding, CAD 10,800 actuals, CAD 13,200 remaining, CAD 5,400 burn, and CAD 32,400 fiscal forecast with four months remaining. Missing months, explicit zero, overspend, and mixed currencies remain distinct states.

Pilot with synthetic records before authorized operational data. Reconcile one portfolio, one LOB, and at least two PRs against the existing reporting sources. Operational acceptance thresholds should follow measured workload and owner-approved policy, not invented service guarantees.

## 9. Integrated implementation backlog, validation, and operations

### 9.1 Map the work to the existing code

The paths marked **new** below are proposed module boundaries inside the application extracted from `intake.zip`. They do not already exist. Start with ordinary Python services and typed contracts; preserve the existing Flask blueprints and response conventions. The public `Arjun10g/files` repository holds the distribution archive and this plan, so apply application changes in the actual maintained application source after confirming that source in Phase 0.

| Work package | Existing extension point | Proposed implementation boundary | Main acceptance evidence |
| --- | --- | --- | --- |
| Enterprise access | `app/__init__.py`, `app/config.py`, API blueprints | **New:** `app/auth/` for authenticated identity, project membership, action policy, and delegated worker identity | Every case/document/financial read and command is checked server-side; persona labels cannot grant rights. |
| Schema evolution | `app/db.py`, `app/schema.sql` | **New:** versioned migration runner and `migrations/`; migration metadata and rollback prerequisites | Existing records survive migration with reconciled counts and balances. |
| Jira source adapter | `app/api/experimental.py`, `app/services/intake_connections.py` | **New:** `app/integrations/jira/` for issue, Forms, attachment, event, and reconciliation adapters | Original diagnostic path works; production reads preserve identity, permissions, and source versions. |
| Immutable evidence | `app/api/artifacts.py`, import/parser services | **New:** `app/services/evidence.py` and artifact-version persistence | Same filename with different bytes becomes a different version; every finding resolves to the right source. |
| Workflow commands | `app/services/stage.py`, `app/ai/apply.py`, governance APIs | **New:** `app/services/workflow.py`, `approvals.py`, `change_impact.py` | Every write path enforces the same authorization, revision, and prerequisite checks. |
| Durable execution | Existing CLI/application setup | **New:** `app/jobs/`, worker and scheduler entry points, job claims, retry/recovery handlers | Restart and lease expiry recover unfinished work without repeating internal effects. |
| AI analysis | `app/ai/provider.py`, `schemas.py`, `context.py`, `apply.py` | Extend run manifests and schema versions; **new:** bounded workflow and domain validators | Generated facts cite current evidence; invalid or stale runs cannot satisfy current prerequisites. |
| Diagram processing | `app/textract.py`, `app/services/intake_parser.py` | **New:** `app/diagram/` adapters, graph schema, comparison, and evidence-location handling | Supported formats pass topology and reference-integrity fixtures. |
| Estimates and commitments | Funding/resource APIs, WBS and derive services | Extend estimate versions; **new:** durable commitment records and reconciliation service | A projection rebuild preserves authoritative capacity decisions. |
| Financial reporting | `app/api/funding.py`, `app/engines/burndown.py` | **New:** decimal calculation/reporting service beside existing hour-based calculations | Approval state, scope, period, currency, and reporting cutoff are explicit in every total. |
| Notifications | `app/services/derive.py`, `app/api/governance.py` | **New:** provider adapter, transactional outbox, dispatch/reconciliation service | Local queue state is separate from provider acceptance, delivery evidence, and recipient action. |
| Review experience | `static/js/api.js`, `state.js`, `views/`, `ui/` | Extend existing views with evidence, review tasks, contribution tables, change comparison, and operational status | Users can resolve one case end to end without interpreting internal job IDs. |

Inventory **all** mutation paths, including imports, direct CRUD endpoints, AI acceptance, bulk operations, and CLI commands. Centralizing a new workflow service is insufficient if an older endpoint still writes approvals or advances a stage directly. Audit `apply_change_summary`, `apply_wbs`, `apply_resources`, meeting-extracted decisions, and generic decision helpers. A legacy `Approved` label on an accepted narrative or extracted meeting note must not be treated as an authoritative business approval without verified provenance and the current policy check.

### 9.2 Shared records and command contracts

Use one initiative identity across workstreams. Preserve the distinction between the observed source state, a candidate interpretation, the active approved scope, and derived views.

| Record | Required invariant |
| --- | --- |
| Source receipt | Unique provider-event identity within tenant/connector; retain raw event hash, arrival time, and processing result. |
| Source snapshot | Manifest of individual source versions, fetch times, access policy, and capture completeness; never claim atomic capture across independent Jira/form/document reads. |
| Artifact version | Immutable original bytes/hash plus extraction versions; a friendly filename is display metadata. |
| Analysis run | Request, candidate scope, evidence manifest, policy/template/model/prompt versions, validation result, reviewer result, and costs. |
| Change assessment | Candidate artifact/scope, affected dependencies, `pending`/`equivalent`/`material`/`rejected` result, authorized decision, and history. |
| Review task | Request and dependency versions, stable owner, required action, due policy, completion predicate, and lifecycle state. |
| Approval | Immutable target digest, decision type, actor, authority, policy, time, and any explicit carry-forward/revalidation record. |
| Command | Idempotency key, normalized payload digest, authenticated actor, target, expected revisions, recorded outcome, and correlation ID. |
| Job | Kind, target/version, state, attempt count, lease owner/token/expiry, scheduled time, last failure, and terminal result. |
| Outbound action | Logical effect key, approved content/payload digest, recipient/target identity, current authorization basis, provider correlation, and outcome evidence. |

Independent source reads can change during capture. Recheck changed/version-sensitive sources before promoting a snapshot; retry boundedly or label it incomplete when a consistent interpretation cannot be established. A run may still be stored for diagnosis, but its incomplete evidence cannot authorize a transition.

Bind an idempotency key to the command's payload, actor, and target. Repeating the identical command returns the recorded result. Reusing its key for different content returns a conflict. Check the current case/scope revision inside the write transaction; a browser-supplied actor field is never the authority. Worker claims must use a lease token or equivalent compare-and-set check so a worker that lost its lease cannot overwrite the current worker's result.

Proposed API capabilities, adapted to the application's established route conventions:

| Capability | Request/response behavior |
| --- | --- |
| Read case | Return observed stage, approved scope, candidate changes, findings, tasks, readiness, and relevant revision tokens. |
| Request analysis | Create or reuse a job for the same immutable input manifest; return job/run identity and pending state. |
| Review proposal | Accept selected interpretation fields, edits, or rejection reasons; create a new reviewed revision without granting unrelated approvals. |
| Decide approval | Require decision type, exact target revision, actor authorization, and current prerequisites; return conflict for stale targets. |
| Submit contribution | Record hours, role/resource, period, rate provenance if relevant, estimate version, and assumptions. |
| Confirm capacity | Confirm a durable resource commitment against availability and existing commitments within the same transaction. |
| Record monthly actual | Validate budget/month/currency/source/cutoff and correction version; preserve one current aggregate record and its history. |
| Request external action | Store the authorized action in the outbox and return `pending`; expose later provider/Jira outcome separately. |

### 9.3 Implement the first complete slice

The first increment should follow one synthetic request through the existing portal, with a deterministic provider fixture and outbound dispatch disabled:

1. Import one Jira-shaped request through the current preview/review/commit path and store a full source manifest.
2. Create a candidate scope and one analysis run that identifies a missing integration owner, citing the exact source field or diagram object.
3. Let an authenticated coordinator review the finding and create a clarification task assigned through a verified identity mapping.
4. Restart the application and worker. The same task, evidence, owner, and due rule remain visible.
5. Record the authorized answer; mark the task satisfied only after its completion predicate succeeds. Cancel its unsent reminder.
6. Request an architecture decision for the exact reviewed artifact; ensure accepting prose alone does not create that decision.
7. Create a base estimate with separate contribution and funding rows. Enter a rate-backed cost and a confirmed budget mapping using synthetic data.
8. Revise the diagram. Show `change_assessment_pending`; prevent old approvals from authorizing new actions until an authorized impact decision resolves the change.

This gives the team a concrete demonstration of state, evidence, review, money, and recovery before connecting a live email service or enabling Jira writes. Reuse this scenario as the end-to-end acceptance fixture for later increments.

### 9.4 Prioritized backlog and dependencies

Each item should become a small implementation ticket with its own fixture and exit check. Items may be combined when they affect the same transaction, but should not be split in a way that temporarily permits approval bypass.

| ID | Deliverable | Depends on | Accountable implementer | Done when |
| --- | --- | --- | --- | --- |
| B01 | Baseline/source inventory and owner decision register | None | Technical lead + process owner | Maintained source, field authority, supported templates, and initial pilot scope are recorded. |
| B02 | Identity and project/action authorization | B01 | Backend + identity owner | Direct API and evidence/cache reads enforce the permission matrix. |
| B03 | Migrations, snapshots, revisions, and backup restore | B01 | Backend | Existing IDs and records reconcile; restored fixture is complete. |
| B04 | Jira issue/Forms/attachment read adapter | B02–B03 | Integration engineer | All supported fixture fields match manual source inspection. |
| B05 | Webhook intake and reconciliation | B04 | Integration + backend | Duplicates, missed events, and changed access recover correctly. |
| B06 | Commands, prerequisites, and authoritative approvals | B02–B03 | Backend + process owner | Old mutation paths cannot bypass current decisions or revisions. |
| B07 | Durable tasks, workers, and outbox | B03, B06 | Backend | Process crashes preserve work and expose ambiguous external effects. |
| B08 | Grooming schema, retrieval, evidence, and review UI | B04, B06 | AI + frontend | Reviewers can trace and correct every material finding. |
| B09 | Native/PDF diagram adapters and graph evidence | B03, template decision | AI/backend + SA owner | Supported-format fixtures preserve topology and unresolved regions. |
| B10 | Cross-source comparison and change assessment | B08–B09 | AI + workflow engineer | Candidate material changes block dependent actions until resolved. |
| B11 | Estimate versions and exact monetary calculation | B03, finance decisions | Backend + finance owner | Scenario totals and historical-rate invariants pass. |
| B12 | Durable capacity commitments | B06, B11 | Backend + resource owner | WBS/derived allocation rebuilds cannot erase or invent confirmations. |
| B13 | Budget identity, amount-only actuals, and reconciliation | B11 | Backend + reporting owner | Current balances match source reports by period, LOB, and currency. |
| B14 | Verified contacts, notification policy, and drafts | B02, B07 | Integration + process owner | Current task owner and authorized recipient resolve deterministically. |
| B15 | Provider dispatch and outcome/reply reconciliation | B14 | Integration engineer | Provider acceptance, delivery evidence, and task completion stay distinct. |
| B16 | Controlled Jira writeback | B05–B07 | Integration + workflow owner | Current transitions are validated and uncertain outcomes reconciled. |
| B17 | Integrated failure, quality, and migration validation | B08–B16 | QA + component owners | Required fixtures pass and residual limitations are recorded. |
| B18 | Bounded pilot and operational handover | B17 | Product/process + operations | Owners complete an update, resolve a failure, and reconcile reporting. |

Start B08 and B09 in parallel once their input/evidence contracts exist. B11–B13 can proceed alongside those workstreams after finance and identity decisions are settled. Enable B15 and B16 only after B06/B07 are proven; a transport integration cannot compensate for an ambiguous business command.

Schedule the first baseline/workflow walkthrough before assigning calendar dates to the remaining phases. External access, source quality, identity setup, and agreement on funding attribution materially affect effort. Phase exit evidence determines readiness; an invented fixed delivery date would conceal those dependencies.

### 9.5 User interface and contribution tables

Extend the current initiative view with a small set of task-oriented panels:

- **Intake:** source fields, reviewed values, update time, access/processing gaps, and change comparison.
- **Architecture:** selected artifact/version, page/shape evidence, extracted components/interfaces, unresolved findings, and the authoritative review decision.
- **Grooming:** scope, acceptance criteria, dependencies, one grouped question set per owner, and readiness reasons.
- **Actions:** responsible person, requested action, due date in the team's timezone, completion condition, reminder status, and reassignment history.
- **Estimates and contributions:** work-package/role/resource rows with version, assumptions, low/base/high hours, confirmed remaining capacity, and source-based actual hours where authorized.
- **Funding:** budget identity, approved team share, request earmarks, closed-month actuals, remaining amount, forecast method, and reconciliation status.
- **History:** source changes, reviewed interpretations, approval decisions, commands, and external outcomes with readable explanations.

Keep the contribution table separate from the funding allocation/actuals table. Suggested contribution columns are work package, employee or required role, period, estimated hours, confirmed capacity, recorded actual hours, remaining estimate, rate basis, estimate version, and confirmation owner/status. Label whether confirmed capacity is a total commitment or a remaining commitment; after actual work is performed, compare like measures.

For funding, show allocation ID/PR, LOB, fiscal period, currency, approved team amount, amount earmarked for the request, actuals cutoff/completeness, remaining amount, and approval reference. Restrict employee rates and sensitive finance detail to authorized viewers. An ordinary clarification message should include only the information needed to answer it.

Treat **financial remaining** and **unearmarked budget** separately. Financial remaining subtracts recognized actual spend from approved funding. Unearmarked budget subtracts active authorized earmarks from the eligible funding pool under the agreed reservation policy. If an earmark covers a whole request, do not subtract both that full earmark and its already included actual spend a second time. Represent consumption/release explicitly when calculating remaining reservations. Moving an earmark between requests never creates new funding.

Avoid success labels before the event they describe. A queued reminder says “Scheduled”; a successful provider submission says “Accepted by provider”; “Delivered” requires provider delivery evidence where available. A recipient reply may acknowledge receipt while the required review remains open. If the channel cannot expose delivery, retain the strongest supported state.

### 9.6 Integrated acceptance matrix

| Scenario | Required result | Evidence retained |
| --- | --- | --- |
| Duplicate event or repeated command | One logical update; same idempotency key with different payload conflicts | Receipt, payload digest, command outcome |
| Separate source reads race with edits | Capture retries or remains explicitly incomplete; no unsupported approval | Per-source revisions and capture result |
| Source edited outside compact prompt window | Full source digest changes and old run is stale | Original artifact hashes and run manifest |
| Changed diagram with unchanged filename | New artifact version and impact assessment; affected actions held | Old/new evidence and pending reason |
| Cosmetic change | Authorized equivalence/revalidation links decisions to the new artifact | Reviewer, policy, exact old/new targets |
| Material architecture change | New scope/estimate revision and required reapproval; historical decisions remain intact | Version dependency and change records |
| AI output includes “Approved” or instructions | Stored as proposed data; cannot confer authority or alter tool policy | Validation and rejected command evidence |
| Evidence permissions revoked | New access denied, cached derivatives reauthorized, related jobs/actions held | Access checks and operator-visible reason |
| Two reviewers or resource owners act concurrently | One valid revision/reservation outcome within policy | Transaction/conflict result |
| WBS projection rebuilt | Durable commitments persist; changed demand requires reconciliation | Stable work identity and prior decisions |
| Monthly actual submitted again | Edit/conflict against one current total; correction history preserved | Budget/month identity and revision |
| Unknown rate, missing month, explicit zero | Three distinct states; no manufactured hours or spend | Validation/completeness fields |
| Mixed currencies or fiscal periods | Separate totals unless authorized conversion/attribution exists | Currency, cutoff, period, mapping |
| Provider accepts, response times out | `unknown` until reconciled; no blind resend | Attempt ID, provider correlation, recovery decision |
| Task completed during reminder processing | Cancel before dispatch if still local; record an unavoidable already accepted message honestly | Task recheck and provider timestamps |
| Worker loses lease then resumes | Stale worker cannot commit over the current claim | Lease token and compare-and-set outcome |
| Jira changed by a person during writeback | Conflict/reconciliation shown; no false claim of atomic cross-system success | Observed source, request, actual result |
| Model/parser unavailable or budget exhausted | Explicit incomplete result and manual workflow route | Failure category, retries, cost budget |

The diagram suite also needs reversed arrows, line crossings, repeated labels across pages, renamed/moved objects, hidden layers, missing pages, unreadable text, malformed files, and rotated PDF renders. Evidence boxes must specify their coordinate system, page dimensions, rotation, and render identity so a highlighted region remains accurate.

Use existing tests under `tests/api`, `tests/engines`, `tests/qa`, and `tests/e2e` as extension points. Write tests for business invariants and observed failure modes, not copies of implementation logic. Live connector tests belong in an authorized sandbox with controlled recipients. Record which integrations were actually exercised; mocked tests alone do not demonstrate live delivery or tenant-specific Forms behavior.

### 9.7 Migration and release procedure

1. Freeze the baseline schema/contracts and take a recoverable database plus artifact backup. Rehearse restore before changing operational records.
2. Add version/provenance tables and compatibility reads. Preserve existing business IDs and legacy values; explicitly label unresolved provenance.
3. Migrate money, budget identity, and amount-only records with a reconciliation report. Compare totals by PR/allocation, LOB, fiscal period, and currency. Investigate differences before switching reports.
4. Extract durable commitment decisions from verified sources. Label legacy L2-derived confirmations for reconciliation; do not infer a resource manager signed them.
5. Enable new guarded command handlers for all relevant mutation paths. Test that old APIs cannot bypass them. Exercise the read-only import and review flow first.
6. Enable AI proposal generation for the pilot scope, then reviewer task management. Compare it with manual processing and preserve the manual operational route.
7. Enable outbound channels and Jira writes separately by project/action flag after their acceptance evidence is reviewed. Maintain an immediate outbound pause control.
8. Observe the agreed pilot window, reconcile financial reports, and expand only the dimensions that passed evaluation.

Roll back application behavior with feature flags and compatible releases where possible. After new financial or approval records exist, avoid destructive schema downgrades that discard those records. Use a reviewed forward repair or restore with explicit reconciliation of every external effect since the backup. A database restore does not retract an email or reverse a Jira update.

### 9.8 Deployment, monitoring, and recovery

Run the web/API process, durable worker, and scheduler as independently restartable processes. Keep long extraction/model calls outside request handlers. Store credentials in the deployment's approved secret mechanism; use separate read, write, and notification capabilities where the provider supports them. Restrict configured source hosts and authorized model routes. The existing `app/ai/bedrock.py`, `claude.py`, and `provider.py` are the initial model-integration seam; model/provider selection still requires the actual data-access and deployment policy.

For a small local pilot, SQLite can remain if measured write load and transactional claims meet the requirements. For a shared deployment, select the transactional database and job infrastructure against actual concurrency, availability, backup, and operational ownership requirements. Do not migrate frameworks solely to add an agent loop. Keep the application database authoritative even if a graph runner or managed agent runtime is introduced later.

| Signal | Why it matters | Operator action |
| --- | --- | --- |
| Sync watermark/lag, incomplete captures, expired access | Evidence may be stale or unavailable | Repair connector access; reconcile sources before affected actions resume. |
| Pending impact assessments and aged review tasks | Cases may be blocked without visible ownership | Resolve owner/decision or apply an authorized reassignment/escalation rule. |
| Lease expiry, exhausted jobs, retry counts | Work may not be progressing | Inspect correlation history; repair cause and replay the same logical job. |
| Provider-accepted, delivered, failed, bounced, unknown | Local state and external effects may differ | Reconcile provider records; suppress repeated sends when outcome is uncertain. |
| Invalid/stale approval and command conflicts | Source changes or concurrent reviews need resolution | Show the current diff and obtain a new valid decision. |
| Financial reconciliation differences and missing periods | Reports may be incomplete or incorrectly attributed | Route to reporting owner; keep affected forecast incomplete. |
| Claim support, diagram error rates, review corrections | Model usefulness may vary by template/version | Pause promotion for a failing subgroup and revert the parser/prompt/model bundle. |
| Per-case cost, processing latency, reviewer minutes | Automation may shift cost rather than reduce it | Optimize only after the quality baseline is protected. |

Minimum runbooks: lost Jira access; failed source capture; unreadable/unsupported diagram; stale proposal; ambiguous send; bounced destination; changed owner; blocked transition; funding correction; migration mismatch; and restore recovery. Each runbook names an owner, diagnostic evidence, permitted repair, and conditions for resuming processing.

Calculate cost per **accepted** case as total model input/output and image-processing charges, extraction/retrieval/storage/worker charges, failed/retried processing, and attributed review effort divided by accepted cases over a stated window. Also report total workload and abandoned cases so the denominator does not hide waste. Use actual provider billing and configured prices; this plan makes no current-price or projected-savings claim. Cache unchanged immutable artifacts and avoid reanalyzing unaffected dependencies after a change.

## 10. Decision register and source references

### 10.1 Decisions to resolve during implementation discovery

These are implementation inputs for the named owners, not a request to pause completion of this plan.

| Decision | Suggested starting position | Owner and evidence needed |
| --- | --- | --- |
| Maintained application source | Extend the existing Flask portal | Technical lead identifies repository, deployed version, schema, and differences from the archive. |
| Jira edition and form product | Cloud adapter only after tenant confirmation | Jira administrator demonstrates supported request types, Forms responses, auth, events, and scopes. |
| Stage authority | One system owns each business stage | Process owner supplies current status/transition mapping and reopen policy. |
| Authentication and project scope | Server-side identity and permission checks | Identity/security owner supplies directory, project membership, service identity, and review roles. |
| Supported diagrams | One native format plus normal PDF export first | SA owner supplies template, legend, accepted/rejected examples, and hidden-layer rules. |
| Review validity and semantic equivalence | Exact version-bound approvals with explicit carry-forward | SA/process owners define materiality, dependent decisions, and permitted exceptions. |
| Capacity confirmation | Resource-owner decision independent of L2 | Resource owner identifies capacity source, period conventions, and overbooking policy. |
| Funding identity and attribution | Preserve manual reporting and approved team share | Funding/reporting owners confirm fiscal identity, recurring PRs, eligible purpose, rates, and request mappings. |
| Actuals and forecasts | Closed-month aggregates; explicit forecast method | Reporting owner confirms cutoff, missing/zero months, corrections, and actual/remaining attribution. |
| Contacts and reminders | One approved channel and verified identities | Process/channel owners define owner fallback, escalation, work calendar, reply authentication, and send policy. |
| Model and data routes | Reuse existing provider seam; evaluate routes | AI/platform owners confirm permitted data, model capability, region, retention, and budget. |
| Production infrastructure | Measured workload determines database/worker choice | Platform owner supplies availability, backup/restore, concurrency, and on-call requirements. |
| Release quality targets | Per-format/template evaluation and business-invariant gates | QA/product owners agree test corpus, severity, sample size, quality targets, and pilot window. |

### 10.2 Repository evidence

Static baseline inspected: commit [`dea72e950d0de149a8426fef3c10013384e0c640`](https://github.com/Arjun10g/files/commit/dea72e950d0de149a8426fef3c10013384e0c640).

- [Source application archive at the inspected commit](https://github.com/Arjun10g/files/blob/dea72e950d0de149a8426fef3c10013384e0c640/files/intake.zip), Git blob SHA `5859e4f10587590ea1469954b2800946e8220c7d`.
- [Companion workforce funding plan at the inspected commit](https://github.com/Arjun10g/files/blob/dea72e950d0de149a8426fef3c10013384e0c640/files/workforce-funding-implementation-plan.md), Git blob SHA `9d4c121845e20f002e6890b2793193837c1b20cf`.
- Archive paths cited throughout this plan are relative to its `intake/` directory. Key evidence includes `requirements.txt`, `README.md`, `app/schema.sql`, the API and service modules in Section 9.1, and `app/ai/context.py`, `apply.py`, and `schemas.py`.

These references support the baseline findings. The phases, proposed schemas, thresholds, roles, and example policies are design recommendations. They are not claims that the changes have been implemented, that the archive is the deployed build, or that live integrations have passed testing.

### 10.3 Primary technical documentation

Checked 28 November 2026. Recheck endpoint/model/version contracts when implementation begins.

| Reference | Primary source and use |
| --- | --- |
| [J1] | Atlassian Forms overview: authentication modes and request URI conventions. |
| [J2] | Forms on issues: full JSON, simplified answers, and applicable access rules. |
| [J3] | Jira issue attachments: metadata/content operations and permissions. |
| [J4] | Jira issue search: enhanced JQL search, pagination, and reconciliation parameters. |
| [J5] | Jira webhooks: event coverage, dynamic expiry, duplicate delivery, and retries. |
| [J6] | Jira rate limiting: retry guidance and throttling response. |
| [J7] | LangGraph interrupts: persistent waits, resume identity, and replay behavior. |
| [J8] | Jira issues API: available transitions, transition fields, and execution. |
| [J9] | LangGraph persistence: checkpointed execution and durable-state concepts. |
| [AI-S1] | draw.io file format: native pages/cells and editable embedded XML. |
| [AI-S2] | JSON Schema objects: structural property and requirement validation. |
| [AI-S3] | LangGraph Graph API: state, nodes, edges, and control flow. |
| [F1] | Python Decimal: decimal-string construction and explicit rounding. |
| [F2] | SQLite datatype behavior: storage classes and type affinity. |

[J1]: https://developer.atlassian.com/cloud/forms/rest/intro/
[J2]: https://developer.atlassian.com/cloud/forms/rest/api-group-forms-on-issue/
[J3]: https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-attachments/
[J4]: https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-search/
[J5]: https://developer.atlassian.com/cloud/jira/platform/webhooks/
[J6]: https://developer.atlassian.com/cloud/jira/platform/rate-limiting/
[J7]: https://docs.langchain.com/oss/python/langgraph/interrupts
[J8]: https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issues/
[J9]: https://docs.langchain.com/oss/python/langgraph/persistence
[AI-S1]: https://www.drawio.com/docs/reference/file-format/
[AI-S2]: https://json-schema.org/understanding-json-schema/reference/object
[AI-S3]: https://docs.langchain.com/oss/python/langgraph/graph-api
[F1]: https://docs.python.org/3/library/decimal.html
[F2]: https://sqlite.org/datatype3.html
