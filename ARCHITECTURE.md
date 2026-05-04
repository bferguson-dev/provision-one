# Architecture: Audit-First Identity Orchestration Engine

## 1. Executive Summary

This project is an **audit-first identity orchestration and reconciliation engine** for employee provisioning, decommissioning, transfers, and access changes across systems such as Active Directory, Google Workspace, Slack, Jira, GitHub, Okta, Intune, Jamf, and Kandji.

The system is not an automation-script launcher. It is a controlled identity workflow platform that turns a human business request into a validated business intent, generates a safe human-readable execution plan, collects required approvals, executes through convergent connectors, verifies the observed output, reconciles drift according to authority rules, and writes a defensible audit record from beginning to end.

The design prioritizes:

- Safety before automation.
- Business intents over primitive connector actions.
- Planning before mutation.
- Approval before sensitive execution.
- Output verification after execution.
- Authority-aware reconciliation to prevent destructive correction loops.
- Tamper-evident audit records.
- Simple, readable, well-documented implementation.
- Future MCP support without coupling the core engine to natural language.

The expected MVP is intentionally narrow: Active Directory plus a mock connector, onboarding, offboarding, transfers, approval workflow, planning/dry-run, blocking offboarding verification, remediation queue, audit subsystem, and role-aware UI for HR, IT, and auditors.

---

## 2. Architectural Principles

### 2.1 Business Intent First

The top-level unit of work is a business intent, not a raw operation.

Examples:

- `ONBOARD_EMPLOYEE`
- `OFFBOARD_EMPLOYEE`
- `TRANSFER_EMPLOYEE`
- `GRANT_ACCESS`
- `REVOKE_ACCESS`
- `SYNC_AUTHORITATIVE_ATTRIBUTE`
- `RECONCILE_DRIFT`
- `REMEDIATE_FAILED_PROVISIONING`

Primitive connector actions such as "create AD user" or "add user to group" only exist underneath the intent layer.

Business intent determines:

- Required fields.
- Risk level.
- Policy checks.
- Approval requirements.
- Connector plan steps.
- Verification requirements.
- Audit retention.
- User-facing explanation.
- MCP safety boundaries.

### 2.2 Orchestration Authority, Not Universal Authority

The system is the authority over the provisioning workflow, approval trail, desired access intent, and some entitlements. It is **not** automatically the authority over every employee attribute.

Examples:

| Data | Likely Authority |
|---|---|
| Employment status | HRIS |
| Manager relationship | HRIS |
| Department | HRIS |
| AD base account | AD/provisioning workflow |
| AD group membership | Provisioning system or AD governance |
| MFA methods | IdP |
| Mailbox existence | Google/Microsoft, requested by provisioning |
| Contractor expiration | Contractor/vendor system |

The system must never "fix" data it does not own without going through authority-aware policy, planning, approval if required, execution, verification, and audit.

### 2.3 Plan Before Execution

The system must never execute directly from a form, API call, CSV row, or future MCP request.

Required flow:

```text
Input -> Request -> Business Intent -> Validation -> Plan -> Confirmation -> Approval -> Execution -> Verification -> Audit Closure
```

The user approves the **plan**, not a vague request.

### 2.4 Convergent Execution

Connectors should not blindly perform imperative actions when a convergent operation is safer.

Prefer:

- Ensure user exists.
- Ensure user is disabled.
- Ensure user is in group.
- Ensure user is not in group.
- Ensure license is assigned.
- Ensure session is revoked.

Avoid blind operations where possible:

- Add user to group.
- Delete account.
- Remove license.

Convergence makes retries safer and supports idempotency.

### 2.5 Verify Outputs

API success is not proof. Every execution must produce observed-state evidence when the target system supports observation.

For offboarding, critical verification blocks success.

### 2.6 Audit Is a Product Feature

Audit is not merely logging. Audit is the defensible record that answers:

- Who requested this?
- Who approved it?
- What was planned?
- What happened?
- What systems were touched?
- What failed?
- What was verified?
- What remained unresolved?
- Was anything manually overridden?
- Was the record tampered with?

### 2.7 Boring, Readable Implementation

This is infrastructure software for IT users. It should be simple enough for a competent IT admin to understand after reading the documentation.

Preferred style:

- Explicit control flow.
- Clear module boundaries.
- No clever metaprogramming.
- No hidden framework magic for critical workflow.
- Plain configuration.
- Comments that explain "why."
- Small functions with obvious names.
- Tests that document behavior.

---

## 3. Top-Level Architecture

### 3.1 Module Diagram

```text
[Input Adapters]
 Web UI | REST API | CLI | CSV | Scheduler | Future MCP | Future HRIS Webhook
        |
        v
[Request Intake Service]
        |
        v
[Business Intent Service]
        |
        v
[Validation Pipeline]
 Schema -> Identity -> Authority -> Permission -> Policy -> Connector Readiness
        |
        v
[Planning Service / Dry-Run Engine]
        |
        v
[Approval Service] <----> [Policy Service]
        |
        v
[Execution Orchestrator]
        |
        v
[Connector Registry]
 AD | Mock | Future Google | Future Slack | Future Jira | Future Okta | Future GitHub
        |
        v
[Output Verification]
        |
        v
[Authority-Aware Reconciliation]
        |
        v
[Remediation Queue / Operator Workflow]

Cross-cutting services:
[Audit Subsystem]
[Operational Logging]
[Security Event Logging]
[Secrets Provider]
[RBAC]
[Configuration Service]
[Notification Service]
[Storage Layer]
```

### 3.2 Final Top-Level Modules

| Module | Owns | Explicitly Does Not Own |
|---|---|---|
| Input Adapters | Convert UI/API/CLI/CSV/future MCP input into normalized request objects | Business policy, connector calls, approvals |
| Request Intake Service | Request IDs, source tracking, duplicate detection, initial audit entry | Interpreting business meaning |
| Business Intent Service | Canonical business intent model, intent normalization | Connector mechanics |
| Validation Pipeline | Ordered validation stages and validation results | External mutations |
| Identity Service | Canonical identity resolution and cross-system identity correlation | Access policy |
| Authority Service | Authority and Ownership Matrix, drift behavior rules | Connector API implementation |
| Permission/RBAC Service | Role permissions, user capabilities, scoped access | Approval logic |
| Policy Service | Allow/deny/approval/verification policy decisions | Collecting approval responses |
| Approval Service | Approval records, approver eligibility, expiration, denial reasons | Policy rules |
| Planning Service | Deterministic execution plan, dry-run, plan hash, stale-plan controls | External mutations |
| Execution Orchestrator | Dependency ordering, idempotency coordination, retries, execution state | Connector-specific API calls |
| Connector Registry | Connector discovery, manifests, health status, contract enforcement | Business policy |
| Connectors | System-specific plan contribution, read-only preflight, convergent execution, observe/verify | Workflow orchestration |
| Verification Service | Immediate post-execution observed-state checks | Long-running drift detection |
| Reconciliation Engine | Desired vs observed comparison using authority rules | Silent mutation of external authority-owned data |
| Remediation Service | Operator action items, retry/manual/escalation workflow | Hiding or suppressing failures |
| Audit Subsystem | Append-only audit trail, hash chain, HMAC/signature framework, export | Debug logging |
| Operational Logging | Troubleshooting details | Defensible audit record |
| Security Event Logging | Permission denials, auth failures, suspicious behavior | General debug logs |
| Secrets Provider | Abstract access to secrets | Storing secrets in config/logs |
| Notification Service | Notify approvers/operators/users | Policy decisions |
| Storage Layer | Persistence for state, audit, config, and read models | Business logic |
| UI Layer | Role-aware views for HR, IT, auditors | Bypassing core workflow |

---

## 4. Request Lifecycle

### 4.1 End-to-End Flow

```text
1. Input received
2. Request ID created
3. Initial audit event written
4. Input normalized into business intent
5. Schema validation
6. Canonical identity validation
7. Authority validation
8. Permission validation
9. Policy evaluation
10. Connector readiness validation
11. Plan generated
12. Plan validated
13. Plan shown to requester
14. Requester confirms plan
15. Approval workflow runs if required
16. Plan revalidated for staleness
17. Execution begins
18. Connector steps execute convergently
19. Immediate observed-state verification
20. Reconciliation compares desired vs observed
21. Remediation created if gaps remain
22. Final audit closure event written
```

### 4.2 MVP External States

Use a small state model for user-facing workflow.

```text
RECEIVED
VALIDATING
AWAITING_CONFIRMATION
AWAITING_APPROVAL
EXECUTING
VERIFYING
REMEDIATION_REQUIRED
COMPLETED
FAILED
CANCELLED
```

### 4.3 Internal Sub-Statuses

Internal sub-statuses may include:

- `SCHEMA_VALIDATING`
- `IDENTITY_VALIDATING`
- `AUTHORITY_VALIDATING`
- `POLICY_CHECKING`
- `CONNECTOR_PREFLIGHT`
- `PLAN_GENERATING`
- `PLAN_STALE`
- `APPROVAL_EXPIRED`
- `STEP_RUNNING`
- `STEP_RETRYING`
- `STEP_SKIPPED_DEPENDENCY_FAILED`
- `VERIFYING_CRITICAL_OFFBOARDING`
- `DELAYED_VERIFICATION_PENDING`
- `REMEDIATION_ESCALATED`

Expose these to IT admins where useful. Hide them from HR users unless plain-language status is needed.

---

## 5. Authority and Ownership

### 5.1 Authority and Ownership Matrix

Every managed object must have ownership metadata.

| Field | Purpose |
|---|---|
| Object type | Attribute, account, group, license, role, session, token, entitlement |
| Authoritative source | HRIS, AD, Okta, Google, provisioning system, etc. |
| Provisioning role | Owner, requester, observer, consumer |
| Can write | Whether this system may directly modify the object |
| Can request | Whether this system may request another system to create/modify it |
| Can observe | Whether this system may read/verify it |
| Drift behavior | Auto-reconcile, alert, ignore, escalate, create sync intent |
| Approval requirement | Never, sometimes, always |
| Security criticality | Whether failure or drift is security-sensitive |
| Retry safety | Safe automatic retry, manual-only, never retry |
| Offboarding block | Whether verification blocks offboarding success |
| Eventual consistency delay | Expected delay before verification is reliable |
| Logging classification | Safe, sensitive, secret, redacted |
| Retention category | Standard, privileged, offboarding, security-critical |

### 5.2 Example Matrix

| Object | Authority | Provisioning Role | Drift Behavior |
|---|---|---|---|
| Employee active status | HRIS | Consumer | Create offboarding intent or alert |
| Department | HRIS | Consumer/requester | Create sync intent |
| Manager | HRIS | Consumer | Alert only |
| AD base account | AD/provisioning workflow | Requester/converger | Verify/remediate |
| AD standard groups | Provisioning system | Owner | Auto-reconcile if safe |
| AD privileged groups | System owner/policy | Owner with approval | Escalate |
| Google mailbox exists | Google | Requester | Verify/remediate |
| Slack membership | Provisioning system or Slack | Depends on config | Matrix-driven |
| MFA methods | IdP | Observer | Alert only |
| Contractor expiration | Contractor system | Consumer | Trigger offboarding intent |

### 5.3 Cascading Change Rule

Cascading changes must be intent-driven.

Bad pattern:

```text
Workday changed department -> reconciliation silently updates AD and Google.
```

Correct pattern:

```text
Workday changed department
-> create SYNC_AUTHORITATIVE_ATTRIBUTE intent
-> validate
-> policy
-> plan
-> approval if needed
-> execution
-> verification
-> audit closure
```

### 5.4 Preventing Destructive Reconciliation

The system prevents destructive reconciliation by requiring:

- Authority lookup before any reconciliation action.
- No mutation of externally owned attributes unless represented as an explicit intent.
- Policy evaluation for all auto-reconciliation decisions.
- Approval for risky or access-changing cascades.
- Audit record for every drift decision.
- Suppression/exception support for accepted drift.
- Operator visibility into reconciliation actions.

---

## 6. Sync Pattern Taxonomy

Authority mapping tells us **who owns what**. Sync pattern tells us **how truth moves**.

This should be a first-class architectural concept.

| Pattern | Example | MVP Support | Behavior |
|---|---|---:|---|
| Request-response | Request Google mailbox creation | Yes | Request action, then verify observed state |
| Polling | Periodically read AD/Google state | Yes | Observe and compare on schedule or after execution |
| Webhook authority | Workday sends employee change | Designed, later | Create internal sync intent |
| Read-only observer | Read MFA state from IdP | Later | Alert only |
| Bidirectional | Legacy system with mixed ownership | Avoid in MVP | Requires explicit conflict policy |
| Eventual-consistency delayed | Google license assignment | Yes as metadata | Delay verification or retry observation |
| Manual attestation | Action cannot be observed by API | Yes | Operator confirms with audit note |

MVP should support request-response and polling. Webhook patterns should be designed but not required for initial delivery.

---

## 7. Business Intents

### 7.1 MVP Intents

| Intent | Purpose | MVP Role |
|---|---|---|
| `ONBOARD_EMPLOYEE` | Create employee base access | User-facing |
| `OFFBOARD_EMPLOYEE` | Disable/revoke access | User-facing |
| `TRANSFER_EMPLOYEE` | Change role/team/department access | User-facing |
| `RECONCILE_DRIFT` | Resolve drift found by reconciliation | Operator-facing |
| `REMEDIATE_FAILED_PROVISIONING` | Resolve failed/incomplete execution | Operator-facing |
| `SYNC_AUTHORITATIVE_ATTRIBUTE` | Apply trusted external change downstream | Designed; may be internal-only in MVP |

### 7.2 Intent Data Structure

Each intent should include:

| Field | Purpose |
|---|---|
| Intent ID | Stable identifier |
| Request ID | Links lifecycle events |
| Intent type | Onboard, offboard, transfer, etc. |
| Requester | Who initiated it |
| Target identity | Who is affected |
| Input source | UI, API, CLI, CSV, future MCP, scheduler |
| Business reason | Human-readable justification |
| Effective time | Now, scheduled, or event-driven |
| Requested template | Role/access template if applicable |
| Requested changes | Desired access/state changes |
| Authority context | Which system owns affected objects |
| Policy context | Policy decision facts |
| Approval context | Required approvals |
| Verification requirements | What must be observed |
| Retention category | Audit retention class |
| Risk level | Derived by policy |

### 7.3 Flat Workflow Rule for MVP

For MVP, intents should not trigger nested intents at runtime.

Allowed:

```text
One parent intent expands into a flat plan with multiple steps.
```

Avoid in MVP:

```text
Intent A starts Intent B which starts Intent C.
```

Nested intent support can come later with explicit parent-child audit boundaries.

---

## 8. Validation Pipeline

Validation is ordered and every stage writes an audit event.

### 8.1 Stage 1: Schema Validation

Checks:

- Required fields present.
- Field types correct.
- Email format valid.
- Username format valid.
- Dates valid.
- Intent type supported.
- Template IDs valid format.
- Group IDs valid format.

### 8.2 Stage 2: Identity Validation

Checks:

- Requester exists.
- Target exists or is allowed to be created.
- Canonical identity mapping is correct.
- No duplicate identity collision.
- Approver identities are resolvable.
- Onboard target does not already exist unless restore/retry is intended.
- Offboard target is the intended person.

### 8.3 Stage 3: Authority Validation

Checks:

- Requested objects are owned, requestable, or observable.
- External authoritative source is known.
- Drift behavior is defined.
- Cascading change is valid.
- The provisioning system is allowed to act.

### 8.4 Stage 4: Permission Validation

Checks:

- Requester may submit the intent.
- Requester is within scope.
- Requester may not approve their own sensitive request.
- Approver has required role.
- Auditor cannot mutate.
- HR cannot manage connector credentials.
- IT cannot bypass approval policy.

### 8.5 Stage 5: Policy Validation

Policy answers:

- Is request allowed?
- Is approval required?
- Which approvals are required?
- Does separation of duty fail?
- Does contractor restriction apply?
- Is privileged access involved?
- Is enhanced audit retention required?
- Is blocking verification required?

### 8.6 Stage 6: Connector Readiness Validation

Checks:

- Connector enabled.
- Connector healthy.
- Credentials valid.
- Required permissions present.
- Required groups/OUs/templates exist.
- Operation supported.
- Rate limit acceptable.
- Known outage flag absent.

### 8.7 Stage 7: Plan Validation

Checks:

- Plan matches intent.
- Dependencies are valid.
- No circular dependency.
- Destructive operations marked.
- Critical offboarding steps included.
- Reversible/compensatable/destructive status clear.
- Verification steps included.
- Stale-plan policy attached.

### 8.8 Stage 8: Human Validation

The plan must be understandable to the intended user role.

HR should understand:

- Who is affected.
- What will happen.
- When it will happen.
- Who needs to approve.
- What systems will be touched.
- Whether anything is risky.
- What happens next.

IT should additionally see:

- Connector steps.
- Dependencies.
- Preconditions.
- Risk flags.
- Verification requirements.
- Remediation strategy.

---

## 9. Planning and Dry-Run

### 9.1 Plan Contents

A generated plan should contain:

| Field | Purpose |
|---|---|
| Plan ID | Stable plan ID |
| Request ID | Correlation |
| Intent ID | Source intent |
| Plan hash | Tamper detection |
| Created at | Timestamp |
| Expires at | Stale-plan control |
| Precondition hash | Captures observed assumptions |
| Target identity | Affected person |
| Affected systems | AD, future Google, Slack, etc. |
| Steps | Ordered execution graph |
| Dependencies | DAG relationships |
| Destructive actions | Explicit list |
| Approval requirements | Required approvers |
| Verification requirements | What must be checked |
| Risk summary | Plain-language risk |
| Compensation notes | Operator guidance |
| Audit retention | Retention class |

### 9.2 Dry-Run Rules

Dry-run may:

- Build the plan.
- Read from external systems.
- Validate existence.
- Validate permissions.
- Estimate impact.
- Show expected changes.

Dry-run must not:

- Create users.
- Disable users.
- Add/remove groups.
- Revoke sessions.
- Assign/remove licenses.
- Modify any external system state.

### 9.3 Stale Plan Handling

Plans are unsafe after context changes.

Required behavior:

- Plans expire.
- Plans include a hash of relevant observed preconditions.
- Before execution, preconditions are revalidated.
- If preconditions changed, execution stops.
- A new plan is generated.
- The invalidated plan and reason are audited.

---

## 10. Execution Model

### 10.1 Execution Principle

Execution is:

```text
convergent, idempotent, dependency-aware, audited, and verified
```

### 10.2 Dependency DAG

Example onboarding DAG:

```text
Create or ensure AD account
    |
    +--> Ensure AD attributes
    |
    +--> Ensure base AD groups
              |
              +--> Future Google account
              |
              +--> Future Slack account
```

Example offboarding DAG:

```text
Disable AD account
Remove privileged groups
Revoke sessions
Disable VPN
Suspend SaaS accounts
Queue mailbox retention
Verify critical access removal
```

### 10.3 Failure Handling

| Failure Type | Handling |
|---|---|
| Validation failure | Stop before plan/execution |
| Approval denial | Stop and audit denial |
| Stale plan | Stop and regenerate |
| Connector unreachable before execution | Stop or queue based on criticality |
| Non-critical onboarding failure | Continue if safe; create remediation |
| Critical offboarding failure | Do not report success; create urgent remediation |
| Unknown connector result | Treat as unsafe until observed state confirms |
| Retry-safe transient failure | Retry with backoff |
| Permanent failure | Escalate to operator |

### 10.4 Duplicate Submission Handling

Use request/orchestrator-level idempotency keys.

Recommended idempotency inputs:

- Intent type.
- Target identity.
- Requested changes.
- Requester.
- Effective time bucket.
- Source system.

Connector-level convergence is the second layer of protection.

---

## 11. Output Verification

### 11.1 Verification Types

| Verification Type | Purpose |
|---|---|
| Immediate read-after-write | Confirm action stuck |
| Delayed verification | Handle eventual consistency |
| Critical offboarding verification | Block success until safe |
| Reconciliation comparison | Desired vs observed |
| Operator confirmation | Human attestation when API cannot verify |

### 11.2 Minimum Safe Offboarding Verification

MVP should block success until these are verified where supported:

| Check | Blocks Success |
|---|---:|
| AD account disabled or locked | Yes |
| Privileged AD groups removed | Yes |
| Admin roles removed | Yes |
| VPN disabled if connector exists | Yes |
| Active sessions revoked if supported | Yes |
| Tokens invalidated if supported | Yes |
| Critical SaaS suspended if connector exists | Yes |
| Mailbox retention/forwarding queued if required by policy | Yes |
| Non-critical group cleanup | No, remediation allowed |
| Low-risk SaaS cleanup | No, remediation allowed |

If a system cannot technically verify something, audit the limitation.

---

## 12. Reconciliation

### 12.1 Reconciliation Outcomes

| Outcome | Meaning |
|---|---|
| Reconciled | Desired and observed match |
| Drift detected | Difference exists |
| Auto-reconcile allowed | System owns object and policy permits correction |
| Alert only | External authority owns object |
| Escalate | Risky or ambiguous difference |
| Create sync intent | Authoritative external change needs downstream update |
| Suppress | Known exception or accepted drift |

### 12.2 Post-Execution Reconciliation

MVP performs reconciliation after execution for the affected identity and affected systems.

### 12.3 Continuous Reconciliation

Phase 2 may add scheduled drift detection across all managed identities and systems.

### 12.4 Reconciliation Safety Rules

- Never mutate an externally owned attribute directly.
- Never silently perform access-changing cascades.
- Never overwrite an authoritative system with stale desired state.
- Always record authority decision.
- Always record reconciliation action or suppression.
- Require approval for high-risk reconciliation.

---

## 13. Remediation

### 13.1 Purpose

Remediation is the operator workflow for incomplete, unsafe, ambiguous, or unverifiable states.

### 13.2 Remediation Item Fields

| Field | Purpose |
|---|---|
| Remediation ID | Stable ID |
| Request ID | Links to original request |
| Target identity | Affected person |
| Failed step | What failed |
| System | Where failure occurred |
| Severity | Critical/high/medium/low/info |
| Security critical | Yes/no |
| Authority owner | Who owns object |
| Likely cause | Human-readable explanation |
| Retry safe | Yes/no |
| Recommended action | Retry/manual/escalate/suppress |
| User impact | Plain-language effect |
| SLA | Expected urgency |
| Operator notes | Human record |
| Final resolution | How it closed |

### 13.3 Severity Levels

| Severity | Example | Handling |
|---|---|---|
| Critical | Offboarded user still active in AD | Immediate alert |
| High | Privileged group removal unverified | Escalate |
| Medium | Google mailbox creation delayed | Retry/remediate |
| Low | Optional Slack channel not joined | Queue follow-up |
| Informational | Delayed verification pending | No action yet |

---

## 14. Approval Workflow

### 14.1 Approval Inputs

Approvals are calculated from:

- Intent type.
- Requester role.
- Target identity.
- Affected systems.
- Affected entitlements.
- Risk level.
- Destructive action flag.
- Privileged access flag.
- Contractor flag.
- Authority ownership rules.
- Policy rules.

### 14.2 MVP Approval Features

| Feature | MVP |
|---|---:|
| Approval required by intent | Yes |
| Approval required by privileged group | Yes |
| Requester cannot approve own sensitive request | Yes |
| Approval expiration | Yes |
| Denial reason required | Yes |
| Sequential approvals | Later |
| Parallel approvals | Later |
| Delegated approval | Later |
| Break-glass workflow | Later, design placeholder |

### 14.3 Approval Audit

Every approval event records:

- Request ID.
- Plan ID.
- Approver identity.
- Approver role.
- Decision.
- Reason.
- Timestamp.
- Policy basis.
- Expiration.
- Whether requester/approver separation was enforced.

---

## 15. Audit Subsystem

### 15.1 Audit Events

Audit these events:

- Request received.
- Input source recorded.
- Intent parsed.
- Identity resolved.
- Validation results.
- Authority decisions.
- Policy decisions.
- Plan generated.
- Plan hash recorded.
- Plan confirmed.
- Approval requested.
- Approval granted/denied/expired.
- Execution started.
- Step started.
- Step completed/failed/skipped.
- Connector safe summary.
- Verification started.
- Verification result.
- Reconciliation decision.
- Remediation item created.
- Operator note added.
- Manual override.
- Final closure.
- Audit integrity check.

### 15.2 Audit Integrity

MVP audit should include:

| Feature | MVP |
|---|---:|
| Append-only records | Yes |
| Monotonic sequence ID | Yes |
| Hash chain | Yes |
| HMAC/signature framework | Yes |
| Signing key ID | Yes |
| Replay nonce | Yes |
| Gap detection | Yes |
| Redaction | Yes |
| Export bundle | Yes |
| External timestamp authority | Later |
| Key rotation | Later, design for it |
| WORM storage | Later/production option |

### 15.3 Log Separation

| Type | Purpose | Examples |
|---|---|---|
| Audit log | Defensible record | Approval granted, plan executed |
| Operational log | Troubleshooting | LDAP timeout, retry count |
| Debug log | Developer diagnostics | Parsed field mapping; always redacted |
| Security event log | Security monitoring | Permission denied, credential failure |

### 15.4 Never Log

Never log:

- Passwords.
- API tokens.
- Private keys.
- Session cookies.
- Raw connector credentials.
- Full credential payloads.
- Secret manager responses.
- Unnecessary PII.
- Full raw external API responses unless explicitly redacted.
- MCP raw prompts if they contain secrets or sensitive personal data.

---

## 16. Connector Contract

### 16.1 Connector Lifecycle

Every connector supports:

```text
1. Health check
2. Capability declaration
3. Plan contribution
4. Read-only preflight validation
5. Convergent execution
6. Observed-state readback
7. Verification report
8. Safe audit summary
9. Remediation suggestion
```

### 16.2 Connector Manifest

Every connector declares:

| Declaration | Required |
|---|---:|
| System name | Yes |
| Version | Yes |
| Supported intents | Yes |
| Supported primitive operations | Yes |
| Required configuration | Yes |
| Required secrets | Yes |
| Required external permissions | Yes |
| Owned attributes | Yes |
| Read-only attributes | Yes |
| Request-only attributes | Yes |
| Rate limits | Yes |
| Retry behavior | Yes |
| Eventual consistency delay | Yes |
| Dangerous operations | Yes |
| Destructive operations | Yes |
| Verification support | Yes |
| Redaction rules | Yes |
| Safe audit fields | Yes |
| Contract tests | Yes |

### 16.3 Required Connector Tests

Every connector must pass tests for:

- Health check.
- Capability declaration.
- Missing config.
- Missing credential.
- Redaction.
- Plan generation.
- Read-only dry-run.
- Idempotent retry.
- Already-converged no-op.
- Execution success.
- Execution partial failure.
- Observed-state readback.
- Verification mismatch.
- Rate limit handling.
- Auth failure handling.
- Safe audit summary.

---

## 17. Security Model

### 17.1 Security Principles

- Deny by default.
- Least privilege.
- Explicit approval for sensitive actions.
- No secrets in logs.
- No hidden execution paths.
- Plan before execution.
- Verify after execution.
- Every denial audited.
- Every privileged action audited.
- Human-readable failure states.

### 17.2 Secrets

MVP requirements:

- Secrets abstraction required.
- Environment variables allowed only for local development.
- Production path must support Vault, Azure Key Vault, AWS Secrets Manager, or similar.
- Secret values never stored in DB, audit, operational logs, debug logs, or exported bundles.

### 17.3 RBAC

| Role | Capabilities |
|---|---|
| HR Admin | Submit onboarding/offboarding/transfer, view plain statuses |
| IT Admin | Manage connectors, view technical detail, remediate failures |
| System Owner | Approve sensitive access, approve privileged actions |
| Auditor | Read-only audit access, export audit bundles |
| Read-Only Viewer | Limited status visibility |
| Break-Glass Admin | Future, tightly audited emergency capability |

### 17.4 Threat Mitigations

| Threat | Mitigation |
|---|---|
| Accidental destructive HR request | Plan preview, policy, approval, plain warnings |
| IT privilege escalation | RBAC, requester/approver separation, audit |
| Compromised connector credential | Least privilege, secrets manager, connector-specific scope |
| Malicious audit modification | Append-only, hash chain, sequence checks |
| Misread MCP command | MCP only proposes intent; user confirms plan |
| Duplicate submission | Idempotency key |
| Stale plan | Expiration and precondition revalidation |
| External drift | Authority-aware reconciliation |
| Partial offboarding | Blocking critical verification |
| Replay old approval | Nonce, approval expiration, request binding |
| Connector bug over-provisions | Contract tests, plan review, verification |
| Manual external change | Drift detection and audit/remediation |

---

## 18. User Experience Model

### 18.1 HR Generalist View

HR sees:

- Plain-language forms.
- Required fields only.
- Clear templates.
- Preview of what will happen.
- Plain-language risk warnings.
- Approval status.
- Calm success/follow-up messages.
- No raw stack traces.
- No scary partial-failure wording unless necessary.

### 18.2 IT Admin View

IT sees:

- Detailed plan.
- Connector health.
- Per-system execution status.
- Audit timeline.
- Remediation queue.
- Raw technical detail where appropriate.
- Exportable logs.
- Connector configuration state.
- Policy/authority configuration.

### 18.3 Auditor View

Auditor sees:

- Read-only audit timeline.
- Export records.
- Integrity check status.
- Approval chain.
- Final verification state.
- Tamper-evidence status.

---

## 19. Data Model

Core entities:

| Entity | Purpose |
|---|---|
| Request | User-submitted or system-generated request |
| BusinessIntent | Canonical business operation |
| CanonicalIdentity | Cross-system identity mapping |
| AuthorityRule | Ownership and drift behavior |
| SyncPattern | How external truth moves |
| PolicyRule | Allow/deny/approval/verification behavior |
| ApprovalRecord | Approval state and decision history |
| Plan | Human-readable, machine-executable plan |
| PlanStep | Individual action in dependency graph |
| ExecutionRun | One execution attempt |
| ExecutionStepResult | Per-step result |
| DesiredState | Intended managed state |
| ObservedState | Readback from external systems |
| ReconciliationResult | Desired vs observed comparison |
| RemediationItem | Operator action item |
| ConnectorManifest | Connector capabilities and rules |
| AuditEvent | Immutable audit record |
| SecurityEvent | Security-relevant event |
| OperationalLog | Troubleshooting record |
| Batch | Future grouping of many requests |

---

## 20. MVP Scope

### 20.1 MVP Includes

- Business intent model.
- Onboard employee.
- Offboard employee.
- Transfer employee.
- Active Directory connector.
- Mock connector.
- Authority Ownership Matrix.
- Sync pattern metadata.
- Simple policy layer.
- Approval workflow.
- Plan/dry-run.
- Human confirmation.
- Stale-plan protection.
- Convergent execution.
- Immediate verification.
- Blocking offboarding verification.
- Post-execution reconciliation.
- Remediation queue.
- Audit subsystem with sequence IDs, hash chain, HMAC/signature framework, and redaction.
- Role-aware HR UI.
- Role-aware IT admin UI.
- Auditor view.
- Audit viewer.
- Connector health page.
- Operator remediation dashboard.
- Shared design/test environment.
- Documentation set.
- Connector contract tests.
- Secret-leak prevention in validation pipeline.

### 20.2 MVP Excludes

- MCP server.
- Manager self-service.
- Full policy DSL.
- Continuous reconciliation across all systems.
- Webhook HRIS integrations.
- Production Google/Slack/Jira connectors.
- Advanced crypto notarization.
- Multi-node deployment.
- Complex async event bus.
- Delegated approvals.
- Break-glass automation.
- Bulk import UI.

### 20.3 Phase 2

- MCP server as input adapter.
- Google Workspace connector.
- Slack connector.
- Jira/GitHub/Okta connector candidates.
- Continuous reconciliation.
- HRIS webhook ingestion.
- Manager self-service.
- Delegated approvals.
- Policy engine expansion.
- Notification integrations.
- Bulk operation support.
- Audit export hardening.

### 20.4 Phase 3

- Advanced cryptographic audit anchoring.
- WORM/cloud audit storage.
- Multi-node deployment.
- More production connectors.
- Compliance reporting packs.
- Break-glass workflow.
- Advanced analytics and drift reporting.

---

## 21. Shared Development and Testing Environment

### 21.1 Environment Principle

The repo should use one shared local development environment, not per-task sandboxes.

Codex, Cline, and human contributors should use the same environment from the repo root.

### 21.2 Preferred Tooling

Use:

- Python 3.12+.
- `uv` for dependency management.
- `pytest` for tests.
- `ruff` for linting and formatting.
- `mypy` or `pyright` for type checking.
- `pip-audit` for Python dependency audit.
- `detect-secrets` or `gitleaks` for secret scanning.
- `pre-commit` for local guardrails.
- Docker Compose for local infrastructure if PostgreSQL/LDAP mocks are needed.
- Makefile or task runner for one-command validation.

### 21.3 Required Standard Commands

Once bootstrapped, every build task should use the shared commands:

```bash
make setup
make test
make lint
make typecheck
make security
make secret-scan
make validate
```

`make validate` must include at minimum:

```text
format/lint check
type check
unit tests
relevant integration or contract tests
secret scan
dependency audit
```

### 21.4 No Repeated Tool Installs Per Task

Tasks should assume the repo-level environment exists.

A task may update dependencies only when the task explicitly requires it.

Do not create isolated ad-hoc environments for each feature task.

### 21.5 Token Conservation Rules for Codex/Cline

To reduce repeated context loading:

- Each task should name the exact files and docs to read.
- Each task should avoid asking Codex to reread the entire repo.
- Architecture decisions should live in stable docs.
- Module-specific notes should live near the module.
- Shared contracts should be centralized.
- Avoid giant tasks that require all context.
- Avoid tiny tasks that require repeating the same setup context.
- Prefer logical task batches with one module focus.
- Every task should update documentation only for touched areas.

---

## 22. Documentation Plan

| Document | Audience | Purpose |
|---|---|---|
| `README.md` | Everyone | What the project is, who it is for |
| `docs/architecture.md` | Developers/IT | Full system design |
| `docs/getting_started.md` | IT admins | Local setup |
| `docs/operator_guide.md` | IT admins | Daily operation |
| `docs/hr_user_guide.md` | HR | How to submit/track requests |
| `docs/auditor_guide.md` | Auditors | How to inspect audit trails |
| `docs/connector_authoring.md` | IT/dev contributors | How to add systems |
| `docs/authority_model.md` | IT/security | Distributed ownership rules |
| `docs/sync_patterns.md` | Developers/IT | How external truth moves |
| `docs/policy_model.md` | IT/security | Policy and approvals |
| `docs/audit_design.md` | Auditors/security | Audit guarantees and limits |
| `docs/threat_model.md` | Security/maintainers | Threats and mitigations |
| `docs/troubleshooting.md` | Operators | Common failures/fixes |
| `docs/configuration_reference.md` | IT admins | Config options |
| `docs/mcp_future_design.md` | Developers/security | Future natural-language path |
| `docs/development_roadmap.md` | Maintainers | MVP/Phase 2/Phase 3 |
| `docs/testing_strategy.md` | Developers | Test expectations |
| `docs/tasking_guidelines.md` | Codex/Cline/humans | How to work tasks efficiently |

---

## 23. Testing Strategy

### 23.1 Required Test Categories

| Test Category | Purpose |
|---|---|
| Intent tests | Ensure requests normalize correctly |
| Schema validation tests | Reject malformed input |
| Identity validation tests | Prevent wrong-user actions |
| Authority tests | Prevent destructive reconciliation |
| Permission tests | Enforce RBAC |
| Policy tests | Verify allow/deny/approval outcomes |
| Approval tests | Prevent self-approval and stale approval |
| Planner tests | Ensure deterministic plans |
| Stale-plan tests | Stop unsafe execution |
| Connector contract tests | Ensure connector safety |
| Idempotency tests | Prevent duplicates |
| Convergence tests | Retry safely |
| Verification tests | Confirm observed state |
| Offboarding tests | Critical checks block success |
| Reconciliation tests | Desired vs observed behavior |
| Remediation tests | Operator guidance generated |
| Audit integrity tests | Hash chain, sequence, HMAC |
| Redaction tests | No secrets leak |
| Secret-scan tests | No committed secrets |
| Dependency audit tests | No known vulnerable dependencies |
| UI role tests | HR/IT/auditor views separated |
| Security event tests | Denials and auth failures logged |
| Future MCP tests | Natural language cannot execute directly |

### 23.2 Per-Task Testing Rule

Every build task must end with:

```bash
make validate
```

If the project is not yet bootstrapped enough for `make validate`, the task must end with the equivalent available checks and document what remains unavailable.

### 23.3 Secret Leak Prevention Is Mandatory

Every build task must include a secret scan.

This is not optional.

At minimum:

```bash
make secret-scan
```

or equivalent direct command until the Makefile exists.

### 23.4 Connector Test Rule

Every connector must ship with:

- Real mode.
- Mock mode.
- Contract test suite.
- Redaction tests.
- Idempotency tests.
- Verification tests.

No connector should be accepted without passing shared connector contract tests.

---

## 24. Ordered Epics and Build Tasks

The tasks below are ordered to prevent building features before the foundation exists.

Each build task has:

- Objective.
- Context to read.
- Deliverables.
- Required tests.
- Dependencies.

For Kanban, use columns:

```text
Backlog -> Ready -> In Progress -> Review -> Test Fixes -> Done
```

### Epic 0: Repository, Shared Environment, and Guardrails

#### Task 0.1: Create repository structure and shared dev environment

**Objective:** Establish one shared repo-level development environment for humans, Codex, and Cline.

**Context to read:**

- `README.md`
- `docs/architecture.md` sections 21-23

**Deliverables:**

- Standard repo directories.
- `pyproject.toml`.
- `uv.lock` if dependencies are resolved.
- `.python-version` if used.
- `Makefile` or task runner.
- `tests/` structure.
- `docs/` structure.
- `.gitignore`.
- `.env.example` with fake values only.

**Required tests/checks:**

- `uv sync`
- `make lint` if available
- `make secret-scan`
- `make validate` if available

**Depends on:** none.

#### Task 0.2: Add security and quality tooling

**Objective:** Add baseline validation tools before application features exist.

**Deliverables:**

- Ruff configuration.
- Type checker configuration.
- Pytest configuration.
- Secret scanning configuration.
- Dependency audit command.
- Pre-commit configuration.
- Baseline CI workflow if GitHub Actions is used.

**Required tests/checks:**

- `make lint`
- `make typecheck`
- `make test`
- `make security`
- `make secret-scan`
- `make validate`

**Depends on:** Task 0.1.

#### Task 0.3: Create tasking and context rules for Codex/Cline

**Objective:** Reduce token waste and prevent agents from rereading the entire repo for every task.

**Deliverables:**

- `docs/tasking_guidelines.md`.
- Task template.
- Context packet guidance.
- Rule: read only specified docs/files unless blocked.
- Rule: update relevant docs only.

**Required tests/checks:**

- `make secret-scan`
- Documentation link check if available
- `make validate`

**Depends on:** Task 0.1.

---

### Epic 1: Core Domain Model

#### Task 1.1: Define core enums and domain vocabulary

**Objective:** Establish shared language before services are built.

**Deliverables:**

- Intent types.
- Request states.
- Risk levels.
- Approval states.
- Execution states.
- Verification states.
- Reconciliation outcomes.
- Remediation severity.
- Logging classifications.

**Required tests/checks:**

- Unit tests for enum stability and serialization.
- `make secret-scan`
- `make validate`

**Depends on:** Epic 0.

#### Task 1.2: Define BusinessIntent and Request models

**Objective:** Implement the top-level request/intent structures.

**Deliverables:**

- Request entity.
- BusinessIntent entity.
- Source metadata.
- Target identity references.
- Business reason fields.
- Retention category fields.

**Required tests/checks:**

- Intent construction tests.
- Schema validation tests.
- Serialization tests.
- `make secret-scan`
- `make validate`

**Depends on:** Task 1.1.

#### Task 1.3: Define CanonicalIdentity model

**Objective:** Establish stable cross-system identity mapping.

**Deliverables:**

- Canonical identity entity.
- External identity references.
- Matching/correlation metadata.
- Collision handling states.

**Required tests/checks:**

- Identity mapping tests.
- Duplicate/collision tests.
- Serialization tests.
- `make secret-scan`
- `make validate`

**Depends on:** Task 1.1.

---

### Epic 2: Audit Foundation

#### Task 2.1: Define AuditEvent model and redaction rules

**Objective:** Build audit structure before workflow logic emits audit events.

**Deliverables:**

- AuditEvent entity.
- Audit event types.
- Redaction classification.
- Safe audit summary format.

**Required tests/checks:**

- Audit event serialization tests.
- Redaction tests.
- Known fake secret redaction test.
- `make secret-scan`
- `make validate`

**Depends on:** Epic 1.

#### Task 2.2: Implement append-only audit writer interface

**Objective:** Create a single interface for writing audit events.

**Deliverables:**

- Audit writer interface.
- Append-only behavior.
- No update/delete path in audit interface.
- Basic storage implementation for MVP.

**Required tests/checks:**

- Append-only tests.
- Attempted mutation rejected.
- `make secret-scan`
- `make validate`

**Depends on:** Task 2.1.

#### Task 2.3: Add hash chain, sequence IDs, and HMAC framework

**Objective:** Make audit tamper-evident in MVP.

**Deliverables:**

- Monotonic sequence handling.
- Previous hash tracking.
- Current hash.
- HMAC/signature field.
- Signing key ID.
- Replay nonce.
- Integrity verification service.

**Required tests/checks:**

- Sequence monotonic tests.
- Gap detection tests.
- Hash tamper detection tests.
- HMAC validation tests.
- Replay nonce uniqueness tests.
- `make secret-scan`
- `make validate`

**Depends on:** Task 2.2.

---

### Epic 3: Authority, Sync, and Policy Foundation

#### Task 3.1: Implement AuthorityRule model and matrix loader

**Objective:** Define ownership and safe drift behavior before reconciliation exists.

**Deliverables:**

- AuthorityRule entity.
- Matrix configuration format.
- Loader/validator.
- Example authority configuration.

**Required tests/checks:**

- Authority config validation tests.
- Unknown ownership rejected.
- Invalid auto-reconcile rejected.
- `make secret-scan`
- `make validate`

**Depends on:** Epic 1.

#### Task 3.2: Implement SyncPattern model

**Objective:** Formalize how truth moves between systems.

**Deliverables:**

- Sync pattern types.
- Eventual consistency metadata.
- Request-response metadata.
- Polling metadata.
- Manual attestation metadata.

**Required tests/checks:**

- Sync pattern validation tests.
- Eventual consistency delay tests.
- `make secret-scan`
- `make validate`

**Depends on:** Task 3.1.

#### Task 3.3: Implement simple PolicyRule model

**Objective:** Provide MVP policy decisions without complex DSL.

**Deliverables:**

- PolicyRule entity.
- PolicyDecision result.
- Approval requirement decision.
- Blocking verification decision.
- Deny decision.

**Required tests/checks:**

- Allow/deny tests.
- Approval-required tests.
- Contractor restriction tests.
- Privileged access tests.
- `make secret-scan`
- `make validate`

**Depends on:** Task 3.1.

---

### Epic 4: Validation Pipeline

#### Task 4.1: Implement schema and identity validation stages

**Objective:** Reject malformed or identity-ambiguous requests early.

**Deliverables:**

- Schema validation stage.
- Identity validation stage.
- Validation result format.
- Audit emission for validation results.

**Required tests/checks:**

- Missing field tests.
- Bad email tests.
- Unknown requester tests.
- Duplicate identity tests.
- Audit event tests.
- `make secret-scan`
- `make validate`

**Depends on:** Epic 1, Epic 2.

#### Task 4.2: Implement authority and permission validation stages

**Objective:** Prevent unsupported or unauthorized changes.

**Deliverables:**

- Authority validation.
- RBAC/permission validation.
- Scope validation placeholder.
- Denial audit events.

**Required tests/checks:**

- Externally owned attribute mutation denied.
- Unauthorized requester denied.
- Auditor mutation denied.
- Denial audit tests.
- `make secret-scan`
- `make validate`

**Depends on:** Task 4.1, Epic 3.

#### Task 4.3: Implement policy and connector readiness validation stages

**Objective:** Complete pre-plan validation.

**Deliverables:**

- Policy validation stage.
- Connector readiness validation interface.
- Validation pipeline orchestration.

**Required tests/checks:**

- Policy deny tests.
- Approval-required tests.
- Connector unavailable tests.
- Full pipeline tests.
- `make secret-scan`
- `make validate`

**Depends on:** Task 4.2.

---

### Epic 5: Connector Registry and Mock Connector

#### Task 5.1: Define connector manifest and base contract

**Objective:** Establish strict connector extension point.

**Deliverables:**

- Connector manifest structure.
- Connector lifecycle interface.
- Connector result types.
- Redaction contract.

**Required tests/checks:**

- Manifest validation tests.
- Missing required declaration tests.
- Redaction contract tests.
- `make secret-scan`
- `make validate`

**Depends on:** Epic 1, Epic 3.

#### Task 5.2: Implement Connector Registry

**Objective:** Load, validate, and expose connectors.

**Deliverables:**

- Registry.
- Health status read model.
- Capability discovery.
- Connector lookup by system/operation.

**Required tests/checks:**

- Connector registration tests.
- Duplicate connector tests.
- Unsupported operation tests.
- Health status tests.
- `make secret-scan`
- `make validate`

**Depends on:** Task 5.1.

#### Task 5.3: Implement mock connector

**Objective:** Provide safe test/demo connector before real AD work.

**Deliverables:**

- Mock connector manifest.
- Mock state store.
- Plan contribution.
- Convergent execution.
- Observe/verify behavior.
- Safe audit summary.

**Required tests/checks:**

- Shared connector contract tests.
- Mock planning tests.
- Idempotency tests.
- Verification mismatch tests.
- Redaction tests.
- `make secret-scan`
- `make validate`

**Depends on:** Task 5.2.

---

### Epic 6: Planning and Dry-Run

#### Task 6.1: Implement Plan and PlanStep models

**Objective:** Represent human-readable and machine-executable plans.

**Deliverables:**

- Plan entity.
- PlanStep entity.
- Dependency representation.
- Risk/destructive flags.
- Verification requirements.

**Required tests/checks:**

- Plan serialization tests.
- Dependency tests.
- Destructive flag tests.
- `make secret-scan`
- `make validate`

**Depends on:** Epic 1, Epic 5.

#### Task 6.2: Implement Planning Service

**Objective:** Convert validated intents into deterministic plans.

**Deliverables:**

- Planning orchestration.
- Connector plan contribution.
- Plan hash.
- Precondition hash.
- Expiration timestamp.

**Required tests/checks:**

- Deterministic plan tests.
- Plan hash tests.
- Connector contribution tests.
- No-mutation dry-run tests.
- `make secret-scan`
- `make validate`

**Depends on:** Task 6.1, Task 5.3.

#### Task 6.3: Implement stale-plan validation

**Objective:** Stop unsafe execution when assumptions changed.

**Deliverables:**

- Plan expiration check.
- Precondition revalidation.
- Plan invalidation audit event.

**Required tests/checks:**

- Expired plan rejected.
- Changed precondition rejected.
- Invalidated plan audit test.
- `make secret-scan`
- `make validate`

**Depends on:** Task 6.2.

---

### Epic 7: Approval Workflow

#### Task 7.1: Implement approval model and state handling

**Objective:** Support policy-driven approvals.

**Deliverables:**

- ApprovalRecord.
- Approval state transitions.
- Approval expiration.
- Denial reason.

**Required tests/checks:**

- Approval state tests.
- Expiration tests.
- Denial reason tests.
- `make secret-scan`
- `make validate`

**Depends on:** Epic 3, Epic 6.

#### Task 7.2: Enforce requester/approver separation

**Objective:** Prevent self-approval for sensitive actions.

**Deliverables:**

- Separation enforcement.
- Sensitive action handling.
- Audit events.

**Required tests/checks:**

- Self-approval denied tests.
- Non-sensitive approval tests.
- Audit denial tests.
- `make secret-scan`
- `make validate`

**Depends on:** Task 7.1.

---

### Epic 8: Execution Orchestrator

#### Task 8.1: Implement execution run and step result models

**Objective:** Track execution attempts and step outcomes.

**Deliverables:**

- ExecutionRun.
- ExecutionStepResult.
- Status mapping.
- Correlation with plan and request.

**Required tests/checks:**

- Execution state tests.
- Step result serialization tests.
- Audit event tests.
- `make secret-scan`
- `make validate`

**Depends on:** Epic 6, Epic 7.

#### Task 8.2: Implement dependency-aware execution

**Objective:** Execute plan steps in safe order.

**Deliverables:**

- DAG traversal.
- Dependency skip behavior.
- Failure classification.
- Retry-safe handling.

**Required tests/checks:**

- Dependency order tests.
- Circular dependency rejected.
- Prerequisite failure skip tests.
- Transient retry tests.
- `make secret-scan`
- `make validate`

**Depends on:** Task 8.1.

#### Task 8.3: Implement idempotency handling

**Objective:** Prevent duplicate requests and unsafe replays.

**Deliverables:**

- Request idempotency key.
- Duplicate request lookup.
- Execution replay behavior.
- Connector convergence coordination.

**Required tests/checks:**

- Duplicate submission tests.
- Replay does not duplicate actions.
- Idempotent connector retry tests.
- `make secret-scan`
- `make validate`

**Depends on:** Task 8.2.

---

### Epic 9: Verification, Reconciliation, and Remediation

#### Task 9.1: Implement observed-state verification

**Objective:** Verify connector outputs after execution.

**Deliverables:**

- Verification result model.
- Connector observe integration.
- Verification audit events.

**Required tests/checks:**

- Successful verification tests.
- Mismatch tests.
- Unknown result tests.
- Audit tests.
- `make secret-scan`
- `make validate`

**Depends on:** Epic 8.

#### Task 9.2: Implement offboarding critical verification

**Objective:** Block offboarding success until critical checks pass.

**Deliverables:**

- Critical verification rules.
- Blocking success behavior.
- Failure-to-remediation behavior.

**Required tests/checks:**

- AD disabled check tests.
- Privileged group removal tests.
- Critical failure blocks success.
- Unverifiable limitation audited.
- `make secret-scan`
- `make validate`

**Depends on:** Task 9.1.

#### Task 9.3: Implement authority-aware reconciliation

**Objective:** Compare desired vs observed safely.

**Deliverables:**

- DesiredState entity.
- ObservedState entity.
- ReconciliationResult.
- Authority-aware action decisions.

**Required tests/checks:**

- Owned attribute auto-reconcile allowed.
- External authority mutation blocked.
- Create sync intent decision test.
- Drift alert tests.
- `make secret-scan`
- `make validate`

**Depends on:** Task 9.1, Epic 3.

#### Task 9.4: Implement remediation queue

**Objective:** Give IT operators actionable failure recovery.

**Deliverables:**

- RemediationItem.
- Severity model.
- Recommended action.
- Operator notes.
- Closure state.

**Required tests/checks:**

- Critical remediation tests.
- Retry-safe classification tests.
- Operator note audit tests.
- Closure tests.
- `make secret-scan`
- `make validate`

**Depends on:** Task 9.2, Task 9.3.

---

### Epic 10: Active Directory Connector

#### Task 10.1: Design AD connector manifest and permission model

**Objective:** Define AD connector behavior before external writes.

**Deliverables:**

- AD connector manifest.
- Required AD permissions.
- Supported operations.
- Owned/read/request attributes.
- Dangerous operations.
- Redaction rules.

**Required tests/checks:**

- Manifest validation.
- Permission declaration tests.
- Redaction tests.
- `make secret-scan`
- `make validate`

**Depends on:** Epic 5.

#### Task 10.2: Implement AD read-only preflight and observe behavior

**Objective:** Safely read AD state before mutations.

**Deliverables:**

- Health check.
- Group existence checks.
- User existence checks.
- Attribute observation.
- Safe error mapping.

**Required tests/checks:**

- Mocked AD read tests.
- Missing group tests.
- Auth failure security event tests.
- No secret logging tests.
- `make secret-scan`
- `make validate`

**Depends on:** Task 10.1.

#### Task 10.3: Implement AD convergent execution

**Objective:** Perform AD changes safely.

**Deliverables:**

- Ensure user exists.
- Ensure user disabled.
- Ensure user in group.
- Ensure user not in group.
- Ensure attributes.
- Safe audit summary.

**Required tests/checks:**

- AD connector contract tests.
- Idempotent retry tests.
- Already-converged no-op tests.
- Failure handling tests.
- No secret leak tests.
- `make secret-scan`
- `make validate`

**Depends on:** Task 10.2, Epic 8.

---

### Epic 11: UI and API MVP

#### Task 11.1: Implement minimal request UI/API

**Objective:** Allow HR/IT to submit MVP intents.

**Deliverables:**

- Onboard form/API.
- Offboard form/API.
- Transfer form/API.
- Plain-language validation errors.
- Request status page.

**Required tests/checks:**

- UI/API request tests.
- HR role visibility tests.
- Bad input tests.
- CSRF/session tests if web sessions exist.
- `make secret-scan`
- `make validate`

**Depends on:** Epic 4, Epic 6.

#### Task 11.2: Implement plan preview and confirmation UI

**Objective:** Make users approve the concrete plan.

**Deliverables:**

- Plan preview.
- Risk summary.
- Affected systems.
- Destructive action warning.
- Confirmation action.

**Required tests/checks:**

- Plan preview tests.
- Destructive warning tests.
- Confirmation audit tests.
- `make secret-scan`
- `make validate`

**Depends on:** Task 11.1, Epic 6.

#### Task 11.3: Implement approval dashboard

**Objective:** Allow approvers to approve/deny safely.

**Deliverables:**

- Pending approvals.
- Approve/deny.
- Denial reason.
- Expiration display.
- Self-approval prevention display.

**Required tests/checks:**

- Approval UI/API tests.
- Self-approval denied.
- Denial reason required.
- Audit tests.
- `make secret-scan`
- `make validate`

**Depends on:** Epic 7.

#### Task 11.4: Implement IT operator views

**Objective:** Give operators useful fire-fighting tools.

**Deliverables:**

- Connector health page.
- Execution detail page.
- Remediation queue.
- Remediation item detail.
- Retry/manual note actions.

**Required tests/checks:**

- IT role visibility tests.
- Remediation action tests.
- Operator note audit tests.
- `make secret-scan`
- `make validate`

**Depends on:** Epic 9.

#### Task 11.5: Implement auditor view

**Objective:** Provide read-only audit visibility.

**Deliverables:**

- Audit timeline.
- Integrity status.
- Export placeholder.
- Approval chain display.
- Verification final state.

**Required tests/checks:**

- Auditor read-only tests.
- Audit timeline tests.
- No mutation allowed tests.
- `make secret-scan`
- `make validate`

**Depends on:** Epic 2, Epic 9.

---

### Epic 12: Documentation

#### Task 12.1: Create core documentation set

**Objective:** Make the project understandable to IT admins, HR users, auditors, and developers.

**Deliverables:**

- `README.md`
- `docs/architecture.md`
- `docs/getting_started.md`
- `docs/operator_guide.md`
- `docs/hr_user_guide.md`
- `docs/auditor_guide.md`

**Required tests/checks:**

- Documentation link check if available.
- `make secret-scan`
- `make validate`

**Depends on:** Epic 0.

#### Task 12.2: Create security and audit documentation

**Objective:** Document trust boundaries and audit guarantees.

**Deliverables:**

- `docs/audit_design.md`
- `docs/threat_model.md`
- `docs/policy_model.md`
- `docs/authority_model.md`
- `docs/sync_patterns.md`

**Required tests/checks:**

- `make secret-scan`
- `make validate`

**Depends on:** Epic 2, Epic 3.

#### Task 12.3: Create developer and connector documentation

**Objective:** Enable future connector expansion.

**Deliverables:**

- `docs/connector_authoring.md`
- `docs/configuration_reference.md`
- `docs/testing_strategy.md`
- `docs/mcp_future_design.md`
- `docs/development_roadmap.md`

**Required tests/checks:**

- `make secret-scan`
- `make validate`

**Depends on:** Epic 5.

---

## 25. Cline Kanban Task Template

Use this template for each Cline card:

```markdown
## Task Title

### Objective
One paragraph explaining the task.

### Context to Read
- README.md
- docs/architecture.md section(s)
- Specific module files only

### Dependencies
- Task IDs that must be complete first

### Deliverables
- File/module outputs
- Tests
- Documentation updates

### Acceptance Criteria
- Behavior expected
- Edge cases handled
- Security/audit expectations met

### Required Commands
- make lint
- make typecheck
- make test
- make secret-scan
- make security
- make validate

### Notes
- Do not create a new environment.
- Use the shared repo environment.
- Do not read the whole repo unless blocked.
- Do not log secrets.
```

---

## 26. Architecture Decision Summary

| Decision | Final Position |
|---|---|
| Core model | Business intents |
| Natural language | Future MCP input adapter only |
| Dry-run | Read-only planning, no mutation |
| Execution | Convergent connector operations |
| Idempotency | Orchestrator primary, connector secondary |
| Authority | Distributed authority matrix |
| Reconciliation | Authority-aware, never destructive |
| Cascading changes | Intent-driven |
| Audit | First-class subsystem |
| Logs | Audit, operational, debug, security separated |
| Secrets | Abstract provider; env only local dev |
| MVP connector | AD plus mock |
| MVP UI | HR, IT, auditor role-aware views |
| Bulk operations | Designed as grouped individual intents, deferred |
| Nested intents | Forbidden in MVP |
| Continuous reconciliation | Deferred |
| Manager self-service | Deferred |
| MCP server | Deferred |
| Testing | Required after every build task |
| Secret scanning | Mandatory after every build task |

---

## 27. Non-Negotiable Implementation Spine

No code path may bypass this spine:

```text
request intake
-> business intent
-> validation
-> authority evaluation
-> policy evaluation
-> planning
-> human confirmation
-> approval if required
-> stale-plan revalidation
-> execution
-> output verification
-> reconciliation
-> remediation if needed
-> audit closure
```

Any shortcut around this flow should be considered a design defect.

