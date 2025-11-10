```markdown
# OctoAcme Project Management Docs

Summary
This folder contains OctoAcme's project management process and program documents. OctoAcme follows an iterative, customer-first approach: projects are validated and initiated with a one‑pager, planned into shippable increments, executed with disciplined CI/CD and review practices, and concluded with a structured release and retrospective to capture improvements.

Workflows & Quality Practices
Work centers on a structured backlog and project board (Backlog → Ready → In Progress → In Review → QA → Done). Pull requests are kept small, include issue links and acceptance criteria, and run automated CI (tests, linting, and security scans) before review. Quality assurance combines unit and integration tests, smoke/end-to-end checks for critical flows, security scanning in CI, and manual QA where needed. Releases follow a checklist (staging smoke tests, rollback/mitigation plan, post-deploy verification) and an incident playbook.

Roles, Communication & Escalation
Roles are explicit to reduce ambiguity: Product Managers (define outcomes/prioritize), Project Managers (coordinate schedules, risks, and communication), Developers (build, test, and review), QA (validate acceptance criteria), and Stakeholders (provide approvals and context). The communication cadence includes daily standups for blockers, weekly delivery syncs, sprint demos, and monthly stakeholder updates. Blockers escalate from team-level triage → PM → Product Lead → Sponsor (or security incident runbook when applicable).

Docs & How to Contribute
- Project Management Overview: docs/octoacme-project-management-overview.md
- Project Initiation Guide: docs/octoacme-project-initiation.md
- Project Planning: docs/octoacme-project-planning.md
- Execution & Tracking: docs/octoacme-execution-and-tracking.md
- Risk Management & Communication: docs/octoacme-risks-and-communication.md
- Release & Deployment Guide: docs/octoacme-release-and-deployment.md
- Retrospective & Continuous Improvement: docs/octoacme-retrospective-and-continuous-improvement.md
- Roles & Personas: docs/octoacme-roles-and-personas.md

To propose updates, use the "Add Content to Project Management Process Docs" issue template (.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml). Link proposed changes to the relevant doc, provide rationale, and include suggested content where possible.
```