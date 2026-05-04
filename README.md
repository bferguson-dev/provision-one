# Audit-First Identity Orchestration Engine

## What This Project Is

This project is an **audit-first identity orchestration and reconciliation engine** for IT and HR teams.

It helps organizations safely manage employee onboarding, offboarding, transfers, and access changes across systems like:

- Active Directory
- Google Workspace
- Slack
- Jira
- GitHub
- Okta
- Intune
- Jamf
- Kandji
- Other future connectors

The system is designed to be simple enough for HR users to operate, powerful enough for IT admins to troubleshoot, and auditable enough to support external security reviews.

---

## What Problem It Fixes

Employee provisioning is often handled with manual checklists, scripts, tickets, spreadsheets, and tribal knowledge.

That creates risk:

- Users may keep access after termination.
- Users may receive the wrong access.
- Manual changes may not be documented.
- Approvals may be unclear.
- Audit evidence may be scattered.
- Scripts may partially fail without anyone noticing.
- Different systems may disagree about the same employee.
- Natural-language automation, if added carelessly, could perform dangerous actions.

This project fixes that by turning provisioning into a controlled workflow:

```text
request -> validated intent -> plan -> approval -> execution -> verification -> audit
```

---

## What Makes This Different

This is not just an automation script runner.

It is designed as an **identity orchestration engine**.

That means:

- It works from business intent, such as "offboard this employee," not raw commands like "remove this group."
- It creates a human-readable plan before doing anything.
- It checks who owns each piece of identity data before changing it.
- It gets approval for risky actions.
- It executes through safe, convergent connector operations.
- It verifies that the result actually happened.
- It creates remediation items when something fails.
- It writes a tamper-evident audit trail from beginning to end.

---

## Core Safety Principle

No request should execute directly.

Every change must follow this spine:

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

If a future feature bypasses this flow, it is probably unsafe.

---

## Who This Is For

### HR Generalists

HR users should be able to:

- Submit onboarding requests.
- Submit offboarding requests.
- Submit employee transfer requests.
- See clear status.
- Understand what will happen before confirming.
- Avoid raw technical details.

### IT Admins

IT admins should be able to:

- Configure connectors.
- Review detailed execution plans.
- Check connector health.
- Troubleshoot failed provisioning.
- Work remediation items.
- Review audit timelines.
- Add future systems safely.

### Auditors

Auditors should be able to answer:

- Who requested the change?
- Who approved it?
- What exactly was planned?
- What actually happened?
- What systems were touched?
- What failed?
- What was verified?
- Was anything manually overridden?
- Was the audit record tampered with?

### Developers and Contributors

Contributors should be able to:

- Understand the system from the docs.
- Add connectors through a clear contract.
- Run the same shared development environment.
- Run the full validation suite.
- Avoid relearning the entire project for every task.

---

## MVP Deliverables

The MVP should include:

- Business intent model.
- Onboard employee.
- Offboard employee.
- Transfer employee.
- Active Directory connector.
- Mock connector for tests and demos.
- Authority and Ownership Matrix.
- Simple policy layer.
- Approval workflow.
- Plan/dry-run.
- Human confirmation.
- Stale-plan protection.
- Convergent execution.
- Immediate output verification.
- Blocking critical verification for offboarding.
- Post-execution reconciliation.
- Remediation queue.
- Tamper-evident audit log with sequence IDs, hash chain, HMAC/signature framework, and redaction.
- Minimal HR UI.
- Minimal IT admin UI.
- Auditor view.
- Connector health page.
- Operator remediation dashboard.
- Shared development and testing environment.
- Documentation.
- Connector contract tests.
- Secret scanning in the validation pipeline.

---

## MVP Does Not Include Yet

The MVP intentionally does **not** include:

- MCP server.
- Manager self-service.
- Full policy DSL.
- Continuous reconciliation across all systems.
- HRIS webhooks.
- Production Google/Slack/Jira connectors.
- Advanced cryptographic notarization.
- Multi-node deployment.
- Complex async event bus.
- Delegated approvals.
- Break-glass workflow.
- Bulk import UI.

The architecture should still prepare for these later.

---

## Phase 1: MVP

Phase 1 builds the safe foundation.

Expected outcomes:

- HR can submit onboarding/offboarding/transfer requests.
- IT can review plans and operate the system.
- AD provisioning works through a safe connector.
- Mock connector supports tests and demos.
- Requests are validated before execution.
- Plans are confirmed before execution.
- Sensitive actions require approval.
- Offboarding verifies critical access removal.
- Failures become remediation items.
- Audit trail is tamper-evident.

---

## Phase 2: Expansion

Phase 2 adds more real-world capability.

Expected additions:

- MCP server as a future input adapter.
- Google Workspace connector.
- Slack connector.
- Jira/GitHub/Okta connector candidates.
- Continuous reconciliation.
- HRIS webhook ingestion.
- Manager self-service.
- Delegated approvals.
- Expanded policy engine.
- Notifications.
- Bulk operation support.
- Audit export hardening.

---

## Phase 3: Production Hardening

Phase 3 improves enterprise readiness.

Expected additions:

- Advanced cryptographic audit anchoring.
- WORM/cloud audit storage.
- Multi-node deployment.
- More production connectors.
- Compliance reporting packs.
- Break-glass workflows.
- Advanced drift reporting.
- Operational analytics.

---

## Development Model

This project should use one shared development environment from the repo root.

Do not create a new sandbox or virtual environment for every task.

Preferred tooling:

- Python 3.12+
- `uv`
- `pytest`
- `ruff`
- `mypy` or `pyright`
- `pip-audit`
- `detect-secrets` or `gitleaks`
- `pre-commit`
- Docker Compose if local infrastructure is needed
- Makefile or task runner

Standard commands should include:

```bash
make setup
make lint
make typecheck
make test
make security
make secret-scan
make validate
```

Every build task must end with:

```bash
make validate
```

`make validate` must include secret scanning.

Secret leak prevention is mandatory after every build task.

---

## Codex and Cline Tasking Guidance

Tasks should be grouped logically so Codex and Cline do not waste context.

Each task should specify:

- What docs to read.
- What files to touch.
- What tests to run.
- What the acceptance criteria are.
- What not to change.

Agents should not reread the entire project for every small task unless blocked.

Use the architecture file and Kanban task file as the main planning sources.

Recommended docs:

- `docs/architecture.md`
- `docs/tasking_guidelines.md`
- `CLINE_KANBAN_TASKS.md`

---

## Project Status

Current status: architecture/design phase.

Next step: implement the repository scaffold, shared development environment, quality/security tooling, and core domain model.

---

## Documentation Map

Expected documentation:

| Document | Purpose |
|---|---|
| `README.md` | Human-readable overview |
| `docs/architecture.md` | Full architecture |
| `CLINE_KANBAN_TASKS.md` | Ordered epics and tasks |
| `docs/getting_started.md` | Setup guide |
| `docs/operator_guide.md` | IT admin operation |
| `docs/hr_user_guide.md` | HR user workflow |
| `docs/auditor_guide.md` | Audit review guide |
| `docs/connector_authoring.md` | Connector development guide |
| `docs/authority_model.md` | Distributed authority model |
| `docs/sync_patterns.md` | Sync behavior model |
| `docs/policy_model.md` | Policy and approvals |
| `docs/audit_design.md` | Audit guarantees |
| `docs/threat_model.md` | Security threats and mitigations |
| `docs/troubleshooting.md` | Common failures and fixes |
| `docs/configuration_reference.md` | Configuration details |
| `docs/mcp_future_design.md` | Future MCP design |
| `docs/development_roadmap.md` | Phase plan |
| `docs/testing_strategy.md` | Required tests |
| `docs/tasking_guidelines.md` | Agent/human task rules |

---

## Design Standard

The system should feel:

- Boring.
- Predictable.
- Auditable.
- Hard to misuse.
- Easy to operate.
- Easy to extend.
- Easy to explain.

That is the standard.

