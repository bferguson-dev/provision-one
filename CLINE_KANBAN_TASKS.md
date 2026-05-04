# Cline Kanban Tasks: Audit-First Identity Orchestration Engine

## Purpose

This file breaks the project into ordered epics and individual implementation tasks suitable for Cline Kanban.

The task order is intentional. Do not build later features before the foundation exists.

Every build task must run the correct tests at the end. This always includes secret leak prevention.

---

## Global Rules for All Tasks

### Shared Environment Rule

Use the repo-level development environment.

Do not create a new sandbox or isolated tool environment per task.

Expected tools:

- Python 3.12+
- `uv`
- `pytest`
- `ruff`
- `mypy` or `pyright`
- `pip-audit`
- `detect-secrets` or `gitleaks`
- `pre-commit`
- Makefile or task runner

### Required End-of-Task Commands

After the environment is created, every build task must run:

```bash
make validate
```

`make validate` must include:

- Lint/format check.
- Type check.
- Unit tests.
- Relevant integration or contract tests.
- Dependency audit.
- Secret scan.

Until `make validate` exists, run the available equivalent commands and document the missing ones.

### Secret Leak Rule

Every build task must run a secret scan.

This is mandatory.

### Token Conservation Rule

Each task includes a "Context to Read" section. Read only those files first.

Do not reread the entire repo unless blocked.

### Kanban Columns

Recommended columns:

```text
Backlog
Ready
In Progress
Review
Test Fixes
Done
```

---

# Epic 0: Repository, Shared Environment, and Guardrails

## Task 0.1: Create repository structure and shared dev environment

### Objective

Establish one shared repo-level development environment for humans, Codex, and Cline.

### Context to Read

- `README.md`
- `docs/architecture.md` sections 21-23 if already present

### Dependencies

None.

### Deliverables

- Standard repo directories.
- `pyproject.toml`.
- `uv.lock` if dependencies are resolved.
- `.python-version` if used.
- `Makefile` or task runner.
- `tests/` structure.
- `docs/` structure.
- `.gitignore`.
- `.env.example` with fake values only.

### Acceptance Criteria

- A contributor can run one setup command from the repo root.
- No task-specific virtual environments are needed.
- No real secrets are present.
- The repo has a clear place for app code, tests, docs, and configuration.

### Required Commands

```bash
uv sync
make secret-scan
make validate
```

If `make validate` is not complete yet, run available checks and document what remains.

---

## Task 0.2: Add security and quality tooling

### Objective

Add baseline validation tools before application features exist.

### Context to Read

- `README.md`
- `docs/architecture.md` section 21
- Files created in Task 0.1

### Dependencies

- Task 0.1

### Deliverables

- Ruff configuration.
- Type checker configuration.
- Pytest configuration.
- Secret scanning configuration.
- Dependency audit command.
- Pre-commit configuration.
- Baseline CI workflow if GitHub Actions is used.

### Acceptance Criteria

- `make validate` exists.
- `make validate` runs all baseline checks.
- Secret scanning is included.
- Dependency audit is included.
- CI uses the same commands as local development.

### Required Commands

```bash
make lint
make typecheck
make test
make security
make secret-scan
make validate
```

---

## Task 0.3: Create tasking and context rules for Codex/Cline

### Objective

Reduce token waste and prevent agents from rereading the entire repo for every task.

### Context to Read

- `README.md`
- `docs/architecture.md`
- `CLINE_KANBAN_TASKS.md`

### Dependencies

- Task 0.1

### Deliverables

- `docs/tasking_guidelines.md`
- Task template.
- Context packet guidance.
- Rule: read only specified docs/files unless blocked.
- Rule: update relevant docs only.

### Acceptance Criteria

- Every future task has a standard format.
- Context reading is limited and intentional.
- The guidance explicitly says not to create per-task environments.

### Required Commands

```bash
make secret-scan
make validate
```

---

# Epic 1: Core Domain Model

## Task 1.1: Define core enums and domain vocabulary

### Objective

Establish shared language before services are built.

### Context to Read

- `docs/architecture.md` sections 2, 4, 7, 19
- `docs/tasking_guidelines.md`

### Dependencies

- Epic 0 complete

### Deliverables

- Intent types.
- Request states.
- Risk levels.
- Approval states.
- Execution states.
- Verification states.
- Reconciliation outcomes.
- Remediation severity.
- Logging classifications.

### Acceptance Criteria

- All core lifecycle vocabulary is centralized.
- Serialization is stable and tested.
- Names are plain and understandable.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

## Task 1.2: Define BusinessIntent and Request models

### Objective

Implement the top-level request and intent structures.

### Context to Read

- `docs/architecture.md` sections 4 and 7
- Domain files from Task 1.1

### Dependencies

- Task 1.1

### Deliverables

- Request entity.
- BusinessIntent entity.
- Source metadata.
- Target identity references.
- Business reason fields.
- Retention category fields.

### Acceptance Criteria

- Requests can be created without connector details.
- Intents can represent onboard, offboard, and transfer.
- Source is tracked for future UI/API/MCP use.
- Intent models do not execute anything.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

## Task 1.3: Define CanonicalIdentity model

### Objective

Establish stable cross-system identity mapping.

### Context to Read

- `docs/architecture.md` sections 8 and 19
- Domain files from Task 1.1

### Dependencies

- Task 1.1

### Deliverables

- Canonical identity entity.
- External identity references.
- Matching/correlation metadata.
- Collision handling states.

### Acceptance Criteria

- The same person can be correlated across systems.
- Duplicate identity collisions are representable.
- No connector-specific logic is embedded in the core identity model.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

# Epic 2: Audit Foundation

## Task 2.1: Define AuditEvent model and redaction rules

### Objective

Build audit structure before workflow logic emits audit events.

### Context to Read

- `docs/architecture.md` sections 15 and 17
- Domain files from Epic 1

### Dependencies

- Epic 1

### Deliverables

- AuditEvent entity.
- Audit event types.
- Redaction classification.
- Safe audit summary format.

### Acceptance Criteria

- Audit event can represent all lifecycle events.
- Sensitive fields are classified.
- Redaction is deterministic and tested.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

## Task 2.2: Implement append-only audit writer interface

### Objective

Create a single interface for writing audit events.

### Context to Read

- `docs/architecture.md` section 15
- Audit files from Task 2.1

### Dependencies

- Task 2.1

### Deliverables

- Audit writer interface.
- Append-only behavior.
- No update/delete path in audit interface.
- Basic storage implementation for MVP.

### Acceptance Criteria

- Audit records cannot be modified through the audit interface.
- Audit events are written consistently.
- Audit write failures are explicit.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

## Task 2.3: Add hash chain, sequence IDs, and HMAC framework

### Objective

Make audit tamper-evident in MVP.

### Context to Read

- `docs/architecture.md` section 15
- Audit files from Tasks 2.1 and 2.2

### Dependencies

- Task 2.2

### Deliverables

- Monotonic sequence handling.
- Previous hash tracking.
- Current hash.
- HMAC/signature field.
- Signing key ID.
- Replay nonce.
- Integrity verification service.

### Acceptance Criteria

- Missing audit records are detectable.
- Tampered audit records are detectable.
- Replayed signatures/nonces are detectable.
- Key ID is recorded.

### Required Commands

```bash
make test
make security
make secret-scan
make validate
```

---

# Epic 3: Authority, Sync, and Policy Foundation

## Task 3.1: Implement AuthorityRule model and matrix loader

### Objective

Define ownership and safe drift behavior before reconciliation exists.

### Context to Read

- `docs/architecture.md` sections 5 and 12
- Domain files from Epic 1

### Dependencies

- Epic 1

### Deliverables

- AuthorityRule entity.
- Matrix configuration format.
- Loader/validator.
- Example authority configuration.

### Acceptance Criteria

- Unknown authority behavior is rejected.
- Externally owned attributes cannot be auto-mutated.
- Auto-reconcile requires explicit ownership.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

## Task 3.2: Implement SyncPattern model

### Objective

Formalize how truth moves between systems.

### Context to Read

- `docs/architecture.md` section 6
- Authority files from Task 3.1

### Dependencies

- Task 3.1

### Deliverables

- Sync pattern types.
- Eventual consistency metadata.
- Request-response metadata.
- Polling metadata.
- Manual attestation metadata.

### Acceptance Criteria

- Authority and sync pattern are separate concepts.
- Eventual consistency delays are representable.
- Bidirectional sync is not silently enabled.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

## Task 3.3: Implement simple PolicyRule model

### Objective

Provide MVP policy decisions without complex DSL.

### Context to Read

- `docs/architecture.md` sections 8, 14, and 17
- Authority files from Task 3.1

### Dependencies

- Task 3.1

### Deliverables

- PolicyRule entity.
- PolicyDecision result.
- Approval requirement decision.
- Blocking verification decision.
- Deny decision.

### Acceptance Criteria

- Policy can allow, deny, or require approval.
- Policy can require blocking verification.
- Policy decisions are auditable.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

# Epic 4: Validation Pipeline

## Task 4.1: Implement schema and identity validation stages

### Objective

Reject malformed or identity-ambiguous requests early.

### Context to Read

- `docs/architecture.md` section 8
- Domain files from Epic 1
- Audit files from Epic 2

### Dependencies

- Epic 1
- Epic 2

### Deliverables

- Schema validation stage.
- Identity validation stage.
- Validation result format.
- Audit emission for validation results.

### Acceptance Criteria

- Malformed requests are rejected before planning.
- Unknown requesters are rejected.
- Ambiguous target identities are rejected.
- Validation results are audited.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

## Task 4.2: Implement authority and permission validation stages

### Objective

Prevent unsupported or unauthorized changes.

### Context to Read

- `docs/architecture.md` sections 5, 8, and 17
- Validation files from Task 4.1
- Authority files from Epic 3

### Dependencies

- Task 4.1
- Epic 3

### Deliverables

- Authority validation.
- RBAC/permission validation.
- Scope validation placeholder.
- Denial audit events.

### Acceptance Criteria

- Externally owned attribute mutation is denied unless represented as valid sync intent.
- Unauthorized requester is denied.
- Auditor mutation is denied.
- Denials are audited.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

## Task 4.3: Implement policy and connector readiness validation stages

### Objective

Complete pre-plan validation.

### Context to Read

- `docs/architecture.md` sections 8, 14, and 16
- Policy files from Task 3.3
- Connector contract files if present

### Dependencies

- Task 4.2

### Deliverables

- Policy validation stage.
- Connector readiness validation interface.
- Validation pipeline orchestration.

### Acceptance Criteria

- Policy denials stop workflow.
- Approval requirements are returned.
- Connector unavailable status stops or marks request according to criticality.
- Full validation pipeline is covered by tests.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

# Epic 5: Connector Registry and Mock Connector

## Task 5.1: Define connector manifest and base contract

### Objective

Establish strict connector extension point.

### Context to Read

- `docs/architecture.md` section 16
- Authority files from Epic 3

### Dependencies

- Epic 1
- Epic 3

### Deliverables

- Connector manifest structure.
- Connector lifecycle interface.
- Connector result types.
- Redaction contract.

### Acceptance Criteria

- A connector cannot load without required manifest fields.
- Manifest declares ownership, logging, verification, and dangerous operations.
- Contract is understandable to IT contributors.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

## Task 5.2: Implement Connector Registry

### Objective

Load, validate, and expose connectors.

### Context to Read

- `docs/architecture.md` section 16
- Connector files from Task 5.1

### Dependencies

- Task 5.1

### Deliverables

- Registry.
- Health status read model.
- Capability discovery.
- Connector lookup by system/operation.

### Acceptance Criteria

- Duplicate connector names are rejected.
- Unsupported operations are rejected.
- Health status is available to validation and UI layers.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

## Task 5.3: Implement mock connector

### Objective

Provide safe test/demo connector before real AD work.

### Context to Read

- `docs/architecture.md` section 16
- Connector registry files

### Dependencies

- Task 5.2

### Deliverables

- Mock connector manifest.
- Mock state store.
- Plan contribution.
- Convergent execution.
- Observe/verify behavior.
- Safe audit summary.

### Acceptance Criteria

- Mock connector passes shared connector contract tests.
- Mock connector supports onboard/offboard/transfer scenarios.
- Mock connector never uses real external systems.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

# Epic 6: Planning and Dry-Run

## Task 6.1: Implement Plan and PlanStep models

### Objective

Represent human-readable and machine-executable plans.

### Context to Read

- `docs/architecture.md` sections 9 and 10
- Domain files from Epic 1

### Dependencies

- Epic 1
- Epic 5

### Deliverables

- Plan entity.
- PlanStep entity.
- Dependency representation.
- Risk/destructive flags.
- Verification requirements.

### Acceptance Criteria

- Plans are serializable.
- Dependencies are explicit.
- Destructive operations are clearly marked.
- Verification requirements are included.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

## Task 6.2: Implement Planning Service

### Objective

Convert validated intents into deterministic plans.

### Context to Read

- `docs/architecture.md` section 9
- Plan files from Task 6.1
- Mock connector files from Task 5.3

### Dependencies

- Task 6.1
- Task 5.3

### Deliverables

- Planning orchestration.
- Connector plan contribution.
- Plan hash.
- Precondition hash.
- Expiration timestamp.

### Acceptance Criteria

- Same input produces same plan.
- Dry-run does not mutate state.
- Plan is human-readable.
- Plan hash changes when relevant content changes.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

## Task 6.3: Implement stale-plan validation

### Objective

Stop unsafe execution when assumptions changed.

### Context to Read

- `docs/architecture.md` section 9.3
- Planning files from Task 6.2

### Dependencies

- Task 6.2

### Deliverables

- Plan expiration check.
- Precondition revalidation.
- Plan invalidation audit event.

### Acceptance Criteria

- Expired plans are rejected.
- Changed preconditions are rejected.
- Invalidated plans are audited.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

# Epic 7: Approval Workflow

## Task 7.1: Implement approval model and state handling

### Objective

Support policy-driven approvals.

### Context to Read

- `docs/architecture.md` section 14
- Policy files from Epic 3
- Plan files from Epic 6

### Dependencies

- Epic 3
- Epic 6

### Deliverables

- ApprovalRecord.
- Approval state transitions.
- Approval expiration.
- Denial reason.

### Acceptance Criteria

- Approval state transitions are valid.
- Expired approvals cannot be used.
- Denials require a reason.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

## Task 7.2: Enforce requester/approver separation

### Objective

Prevent self-approval for sensitive actions.

### Context to Read

- `docs/architecture.md` sections 14 and 17
- Approval files from Task 7.1

### Dependencies

- Task 7.1

### Deliverables

- Separation enforcement.
- Sensitive action handling.
- Audit events.

### Acceptance Criteria

- Sensitive self-approval is denied.
- Denial is audited.
- Non-sensitive approval follows policy.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

# Epic 8: Execution Orchestrator

## Task 8.1: Implement execution run and step result models

### Objective

Track execution attempts and step outcomes.

### Context to Read

- `docs/architecture.md` sections 10 and 19
- Plan files from Epic 6

### Dependencies

- Epic 6
- Epic 7

### Deliverables

- ExecutionRun.
- ExecutionStepResult.
- Status mapping.
- Correlation with plan and request.

### Acceptance Criteria

- Execution run links to request, intent, and plan.
- Step result captures success, failure, skipped, unknown.
- Step results are auditable.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

## Task 8.2: Implement dependency-aware execution

### Objective

Execute plan steps in safe order.

### Context to Read

- `docs/architecture.md` section 10
- Execution files from Task 8.1
- Connector registry files

### Dependencies

- Task 8.1

### Deliverables

- DAG traversal.
- Dependency skip behavior.
- Failure classification.
- Retry-safe handling.

### Acceptance Criteria

- Steps execute in dependency order.
- Dependency failure skips dependent steps.
- Circular dependencies are rejected.
- Retry-safe transient failures retry according to policy.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

## Task 8.3: Implement idempotency handling

### Objective

Prevent duplicate requests and unsafe replays.

### Context to Read

- `docs/architecture.md` sections 10.4 and 17
- Execution files from Task 8.2

### Dependencies

- Task 8.2

### Deliverables

- Request idempotency key.
- Duplicate request lookup.
- Execution replay behavior.
- Connector convergence coordination.

### Acceptance Criteria

- Duplicate submissions do not duplicate external actions.
- Replays return existing status where appropriate.
- Connector convergence is used as secondary safety.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

# Epic 9: Verification, Reconciliation, and Remediation

## Task 9.1: Implement observed-state verification

### Objective

Verify connector outputs after execution.

### Context to Read

- `docs/architecture.md` section 11
- Execution files from Epic 8
- Connector files from Epic 5

### Dependencies

- Epic 8

### Deliverables

- Verification result model.
- Connector observe integration.
- Verification audit events.

### Acceptance Criteria

- Successful execution is verified by observed state when supported.
- Unknown result is not treated as success.
- Verification result is audited.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

## Task 9.2: Implement offboarding critical verification

### Objective

Block offboarding success until critical checks pass.

### Context to Read

- `docs/architecture.md` section 11.2
- Verification files from Task 9.1

### Dependencies

- Task 9.1

### Deliverables

- Critical verification rules.
- Blocking success behavior.
- Failure-to-remediation behavior.

### Acceptance Criteria

- AD disabled check can block success.
- Privileged group removal check can block success.
- Unverifiable critical checks are audited.
- Critical failure creates urgent remediation.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

## Task 9.3: Implement authority-aware reconciliation

### Objective

Compare desired vs observed safely.

### Context to Read

- `docs/architecture.md` sections 5 and 12
- Authority files from Epic 3
- Verification files from Task 9.1

### Dependencies

- Task 9.1
- Epic 3

### Deliverables

- DesiredState entity.
- ObservedState entity.
- ReconciliationResult.
- Authority-aware action decisions.

### Acceptance Criteria

- Owned attributes can be auto-reconciled only when policy allows.
- External authority mutation is blocked.
- Sync intent is created for external authority cascades.
- Drift alerts are generated.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

## Task 9.4: Implement remediation queue

### Objective

Give IT operators actionable failure recovery.

### Context to Read

- `docs/architecture.md` section 13
- Reconciliation files from Task 9.3

### Dependencies

- Task 9.2
- Task 9.3

### Deliverables

- RemediationItem.
- Severity model.
- Recommended action.
- Operator notes.
- Closure state.

### Acceptance Criteria

- Critical remediation is clearly marked.
- Retry-safe classification is shown.
- Operator notes are audited.
- Remediation closure is audited.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

# Epic 10: Active Directory Connector

## Task 10.1: Design AD connector manifest and permission model

### Objective

Define AD connector behavior before external writes.

### Context to Read

- `docs/architecture.md` section 16
- Connector files from Epic 5
- Authority files from Epic 3

### Dependencies

- Epic 5

### Deliverables

- AD connector manifest.
- Required AD permissions.
- Supported operations.
- Owned/read/request attributes.
- Dangerous operations.
- Redaction rules.

### Acceptance Criteria

- AD connector uses least-privilege assumptions.
- Dangerous operations are explicitly declared.
- No domain admin assumption unless documented as unavoidable.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

## Task 10.2: Implement AD read-only preflight and observe behavior

### Objective

Safely read AD state before mutations.

### Context to Read

- `docs/architecture.md` sections 8.6 and 16
- AD manifest from Task 10.1

### Dependencies

- Task 10.1

### Deliverables

- Health check.
- Group existence checks.
- User existence checks.
- Attribute observation.
- Safe error mapping.

### Acceptance Criteria

- AD reads are safe and redacted.
- Missing groups are handled cleanly.
- Auth failures create security events.
- Secrets do not appear in logs.

### Required Commands

```bash
make test
make security
make secret-scan
make validate
```

---

## Task 10.3: Implement AD convergent execution

### Objective

Perform AD changes safely.

### Context to Read

- `docs/architecture.md` sections 10 and 16
- AD files from Task 10.2
- Execution files from Epic 8

### Dependencies

- Task 10.2
- Epic 8

### Deliverables

- Ensure user exists.
- Ensure user disabled.
- Ensure user in group.
- Ensure user not in group.
- Ensure attributes.
- Safe audit summary.

### Acceptance Criteria

- AD connector passes shared connector contract tests.
- Retrying does not duplicate actions.
- Already-converged state returns no-op success.
- Failures are classified correctly.
- No secrets leak.

### Required Commands

```bash
make test
make security
make secret-scan
make validate
```

---

# Epic 11: UI and API MVP

## Task 11.1: Implement minimal request UI/API

### Objective

Allow HR/IT to submit MVP intents.

### Context to Read

- `docs/architecture.md` sections 3, 4, 7, 18
- Validation files from Epic 4

### Dependencies

- Epic 4
- Epic 6

### Deliverables

- Onboard form/API.
- Offboard form/API.
- Transfer form/API.
- Plain-language validation errors.
- Request status page.

### Acceptance Criteria

- HR can submit supported intents.
- Bad input gets plain-language errors.
- Raw stack traces are never shown.
- Requests enter the standard lifecycle.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

## Task 11.2: Implement plan preview and confirmation UI

### Objective

Make users approve the concrete plan.

### Context to Read

- `docs/architecture.md` sections 9 and 18
- Planning files from Epic 6

### Dependencies

- Task 11.1
- Epic 6

### Deliverables

- Plan preview.
- Risk summary.
- Affected systems.
- Destructive action warning.
- Confirmation action.

### Acceptance Criteria

- User confirms a plan, not just a request.
- Destructive actions are clearly marked.
- Confirmation is audited.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

## Task 11.3: Implement approval dashboard

### Objective

Allow approvers to approve or deny safely.

### Context to Read

- `docs/architecture.md` sections 14 and 18
- Approval files from Epic 7

### Dependencies

- Epic 7

### Deliverables

- Pending approvals.
- Approve/deny actions.
- Denial reason.
- Expiration display.
- Self-approval prevention display.

### Acceptance Criteria

- Approvers only see requests they may approve.
- Denial reason is required.
- Self-approval is prevented for sensitive requests.
- Approval decisions are audited.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

## Task 11.4: Implement IT operator views

### Objective

Give operators useful fire-fighting tools.

### Context to Read

- `docs/architecture.md` sections 13 and 18
- Remediation files from Epic 9

### Dependencies

- Epic 9

### Deliverables

- Connector health page.
- Execution detail page.
- Remediation queue.
- Remediation item detail.
- Retry/manual note actions.

### Acceptance Criteria

- IT can see what failed and why.
- IT can see if retry is safe.
- Operator notes are audited.
- Critical remediation is obvious.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

## Task 11.5: Implement auditor view

### Objective

Provide read-only audit visibility.

### Context to Read

- `docs/architecture.md` sections 15 and 18
- Audit files from Epic 2

### Dependencies

- Epic 2
- Epic 9

### Deliverables

- Audit timeline.
- Integrity status.
- Export placeholder.
- Approval chain display.
- Verification final state.

### Acceptance Criteria

- Auditor cannot mutate anything.
- Audit timeline answers who/what/when/why/result.
- Integrity status is visible.

### Required Commands

```bash
make test
make secret-scan
make validate
```

---

# Epic 12: Documentation

## Task 12.1: Create core documentation set

### Objective

Make the project understandable to IT admins, HR users, auditors, and developers.

### Context to Read

- `README.md`
- `docs/architecture.md`

### Dependencies

- Epic 0

### Deliverables

- `README.md`
- `docs/architecture.md`
- `docs/getting_started.md`
- `docs/operator_guide.md`
- `docs/hr_user_guide.md`
- `docs/auditor_guide.md`

### Acceptance Criteria

- Each audience has a starting point.
- Docs are written for IT admins, not only software engineers.
- MVP behavior is clearly explained.

### Required Commands

```bash
make secret-scan
make validate
```

---

## Task 12.2: Create security and audit documentation

### Objective

Document trust boundaries and audit guarantees.

### Context to Read

- `docs/architecture.md` sections 5, 15, and 17

### Dependencies

- Epic 2
- Epic 3

### Deliverables

- `docs/audit_design.md`
- `docs/threat_model.md`
- `docs/policy_model.md`
- `docs/authority_model.md`
- `docs/sync_patterns.md`

### Acceptance Criteria

- Audit guarantees and limitations are honest.
- Threat model covers realistic misuse and compromise scenarios.
- Authority model explains destructive reconciliation prevention.

### Required Commands

```bash
make secret-scan
make validate
```

---

## Task 12.3: Create developer and connector documentation

### Objective

Enable future connector expansion.

### Context to Read

- `docs/architecture.md` sections 16, 21, 23, and 24

### Dependencies

- Epic 5

### Deliverables

- `docs/connector_authoring.md`
- `docs/configuration_reference.md`
- `docs/testing_strategy.md`
- `docs/mcp_future_design.md`
- `docs/development_roadmap.md`

### Acceptance Criteria

- A contributor can understand how to add a connector.
- Testing expectations are clear.
- MCP is described as a future adapter, not a core dependency.

### Required Commands

```bash
make secret-scan
make validate
```

---

# Final Implementation Reminder

No code path may bypass:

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

Any shortcut around this flow is a design defect.

