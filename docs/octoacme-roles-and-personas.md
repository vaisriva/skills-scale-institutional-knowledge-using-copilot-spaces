# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Release Managers

### Role Summary
Release Managers coordinate release readiness and deployment activities across the team. They create a clear path from accepted work to a verified production release.

### Responsibilities
- Coordinate release schedules, deployment windows, and stakeholder communications
- Maintain release checklists, rollback plans, and go/no-go readiness evidence
- Confirm that acceptance criteria, CI checks, security scans, and smoke tests are complete
- Coordinate incidents and mitigations during deployment or rollback
- Document release outcomes and notable follow-up work

### Goals
- Deliver predictable, low-risk releases
- Make release readiness and rollback ownership explicit
- Improve post-deployment verification and stakeholder visibility

### Interactions with Existing Roles
- Work with **Project Managers** on release timelines, dependencies, and risk escalation.
- Work with **Product Managers** to confirm scope, readiness, release notes, and customer messaging.
- Work with **Developers** on deployment artifacts, automation, and technical rollback steps.
- Collaborate with QA and Operations representatives to verify quality and production readiness.

---

## QA/Testing Leads

### Role Summary
QA/Testing Leads own the quality strategy and validate that delivered work meets agreed acceptance criteria. They help the team identify quality risks early and provide evidence for release decisions.

### Responsibilities
- Define test strategy and test coverage for features and integrations
- Clarify acceptance criteria and coordinate exploratory, manual, and automated testing
- Triage defects, track quality trends, and verify fixes
- Prepare smoke and regression test plans for critical flows
- Report quality risks and readiness status to delivery leads

### Goals
- Prevent defects from reaching production
- Keep acceptance criteria measurable and testable
- Provide consistent quality evidence for delivery decisions

### Interactions with Existing Roles
- Partner with **Developers** on testability, automation, defect investigation, and fixes.
- Partner with **Product Managers** to refine acceptance criteria and customer-impact expectations.
- Partner with **Project Managers** to surface quality risks, dependencies, and schedule impacts.
- Work with the Release Manager on go/no-go checks and post-deployment verification.

---

## Business Sponsors

### Role Summary
Business Sponsors provide executive sponsorship, business context, and authority for major project decisions. They help ensure the project remains aligned with organizational priorities.

### Responsibilities
- Confirm strategic need and approve major scope or funding decisions
- Resolve high-impact tradeoffs and remove organizational blockers
- Champion stakeholder alignment and organizational adoption
- Review progress against business objectives and success metrics
- Support material escalations that affect customer value or business outcomes

### Goals
- Keep delivery aligned with strategic and measurable outcomes
- Enable timely decisions on significant risks and tradeoffs
- Maintain strong stakeholder sponsorship and organizational support

### Interactions with Existing Roles
- Work with **Product Managers** to align the roadmap, outcomes, and prioritization.
- Work with **Project Managers** on major decisions, sponsor-level escalation, and status.
- Provide business context to **Developers** and QA when important tradeoffs affect scope or risk.
- Coordinate with other stakeholders and Release Managers on high-impact communications and adoption.

---

## Security Leads

### Role Summary
Security Leads define security requirements and guide risk assessment, remediation, and incident response for project work.

### Responsibilities
- Define relevant threat, compliance, privacy, and security requirements
- Review designs and releases for security risks and required controls
- Coordinate vulnerability triage and remediation priorities
- Provide guidance for secure implementation and security testing
- Lead or coordinate security incident communication and follow-up

### Goals
- Reduce security and compliance risk
- Integrate security decisions early in delivery
- Maintain clear ownership for vulnerabilities and incident actions

### Interactions with Existing Roles
- Partner with **Developers** on secure design, implementation, and remediation.
- Advise **Product Managers** on security tradeoffs that affect scope or customer outcomes.
- Work with **Project Managers** to track security risks, dependencies, and release gates.
- Coordinate with Release Managers on security scans and deployment approvals.

---

## Support and Operations Representatives

### Role Summary
Support and Operations Representatives represent production support, operational readiness, and customer-impact concerns. They help ensure the team can monitor, support, and recover the delivered service.

### Responsibilities
- Define support, monitoring, capacity, runbook, and incident requirements
- Prepare support teams for new features, migrations, and known issues
- Review observability and operational risk during planning and release readiness
- Coordinate operational incidents and communicate customer impact
- Capture recurring operational issues and improvement opportunities

### Goals
- Improve production stability and supportability
- Reduce time to detect, diagnose, and resolve incidents
- Create an effective transition from delivery to ongoing operations

### Interactions with Existing Roles
- Partner with **Developers** on observability, runbooks, troubleshooting, and remediation.
- Partner with **Product Managers** on customer impact, known issues, and support messaging.
- Work with **Project Managers** to track operational milestones and unresolved risks.
- Coordinate with Release Managers on deployment readiness, monitoring, rollback, and announcements.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

