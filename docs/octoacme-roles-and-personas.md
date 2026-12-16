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

## UX/Design Leads

### Role Summary
UX/Design Leads turn customer and research insights into usable flows, interactions, and design standards. They ensure the team considers usability and accessibility throughout discovery and delivery.

### Responsibilities
- Lead experience mapping, interaction design, prototypes, and accessibility reviews
- Translate customer and research insights into user flows and acceptance criteria
- Facilitate design critiques and maintain shared design patterns
- Identify usability risks and validate whether delivered work meets the intended experience

### Goals
- Improve usability, accessibility, and consistency
- Reduce rework caused by unclear or untested experience decisions
- Create product increments that solve real customer problems

### Typical Communication
- Work with Product Managers to align customer problems, priorities, and success measures
- Partner with Developers on feasibility, implementation details, and design reviews
- Collaborate with QA/Testing on usability, accessibility, and acceptance validation
- Share prototypes, user findings, and design decisions with stakeholders

---

## Engineering/Technical Leads

### Role Summary
Engineering/Technical Leads provide technical direction and help the team make architecture, integration, and implementation decisions that support reliable delivery.

### Responsibilities
- Define architecture and technical approaches for cross-component work
- Review significant design decisions and identify technical risks and dependencies
- Support estimates, capacity decisions, and feasible sequencing
- Establish engineering practices for maintainability, observability, and operational readiness

### Goals
- Deliver scalable, maintainable, and observable solutions
- Resolve technical ambiguity early and avoid preventable integration problems
- Balance product delivery needs with sound engineering trade-offs

### Typical Communication
- Partner with Product Managers on scope, feasibility, and trade-offs
- Work with Developers on implementation quality and technical reviews
- Coordinate with Project Managers on dependencies, estimates, and delivery risks
- Collaborate with QA/Testing and Release/DevOps Leads on testability and production readiness

---

## QA/Test Leads

### Role Summary
QA/Test Leads own the test strategy and help the team define evidence for release readiness. They ensure quality decisions are based on clear coverage, risk, and acceptance criteria.

### Responsibilities
- Define test scope, approaches, environments, and quality gates
- Turn acceptance criteria into meaningful manual and automated coverage
- Coordinate unit, integration, end-to-end, and smoke testing
- Triage defects, report quality risks, and verify fixes

### Goals
- Prevent defects from reaching customers and detect issues early
- Keep test coverage aligned with customer and business risk
- Improve release confidence and speed

### Typical Communication
- Work with Product Managers and UX/Design Leads to clarify acceptance criteria
- Partner with Developers on testability, reproducible defects, and automation
- Advise Project Managers and Release/DevOps Leads on quality risks and readiness
- Coordinate with Security and Data/Analytics Leads when those areas require specialized validation

---

## Release/DevOps Leads

### Role Summary
Release/DevOps Leads coordinate deployment readiness, operational controls, and rollback planning. They help teams deliver changes predictably and observe them safely in production.

### Responsibilities
- Plan deployment windows, environments, migrations, and rollback or mitigation steps
- Maintain and improve CI/CD pipelines and deployment automation
- Define monitoring, alerting, and post-deployment verification
- Coordinate release communications and operational handoffs

### Goals
- Reduce deployment risk and recovery time
- Increase release repeatability and observability
- Ensure the team is prepared to operate what it delivers

### Typical Communication
- Coordinate with Engineering/Technical Leads on application and infrastructure dependencies
- Partner with QA/Test Leads on smoke tests and release verification
- Work with Project Managers on timing, readiness, stakeholder updates, and risk tracking
- Collaborate with Security Leads on production controls and incident response

---

## Security Leads

### Role Summary
Security Leads establish and validate security expectations across planning, delivery, release, and operations.

### Responsibilities
- Identify security requirements, threats, and control gaps
- Review architecture and changes for meaningful security risk
- Coordinate vulnerability triage and remediation priorities
- Support incident escalation and security-focused verification

### Goals
- Prevent security incidents and reduce the impact of vulnerabilities
- Make security requirements clear and actionable for delivery teams
- Improve incident readiness and accountability

### Typical Communication
- Work with Engineering/Technical Leads and Developers on secure design and remediation
- Partner with QA/Test Leads on security testing and release gates
- Provide Project Managers with risk context, ownership, and escalation needs
- Coordinate with on-call and stakeholder teams during security incidents

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads define how project outcomes are measured and ensure teams can trust the evidence used to make decisions.

### Responsibilities
- Define instrumentation, metrics, dashboards, and measurement plans
- Translate success metrics into data requirements and acceptance checks
- Validate data quality and investigate unexpected trends
- Summarize outcomes and learning for delivery and stakeholder review

### Goals
- Make success and impact observable
- Improve the quality and consistency of product decisions
- Ensure teams can learn quickly from customer and operational data

### Typical Communication
- Work with Product Managers to define success metrics and interpretation
- Partner with Developers and Engineering/Technical Leads on instrumentation and event quality
- Collaborate with QA/Test Leads on data validation and reporting checks
- Share findings and decisions with Project Managers and stakeholders

---

## Customer/Support Representatives

### Role Summary
Customer/Support Representatives represent customer impact, support readiness, and operational feedback across planning and delivery.

### Responsibilities
- Collect and prioritize recurring customer issues and support themes
- Explain known limitations, support implications, and adoption risks
- Coordinate enablement materials, support routing, and rollout feedback
- Surface customer and operational evidence for backlogs and retrospectives

### Goals
- Reduce customer friction and support escalations
- Improve readiness for launches and changes
- Keep delivery decisions grounded in real customer impact

### Typical Communication
- Work with Product Managers to prioritize customer and operational needs
- Partner with UX/Design Leads on usability feedback and customer journeys
- Coordinate with Developers and QA/Test Leads on defects, validation, and limitations
- Collaborate with Project Managers and Release/DevOps Leads on rollout readiness and stakeholder communication

---

## Cross-functional handoffs

- **Problem and experience:** Product Managers define the customer problem and success measures; UX/Design Leads convert those inputs into usable flows and validate the resulting experience.
- **Technical direction and implementation:** Engineering/Technical Leads set technical direction and integration expectations; Developers implement the solution and raise scope or delivery trade-offs.
- **Acceptance and quality:** Product Managers and UX/Design Leads define outcome and experience criteria; QA/Test Leads own the test strategy and report readiness risks, while Developers resolve defects.
- **Release readiness:** Release/DevOps Leads own deployment and rollback planning; QA/Test Leads validate quality gates; Project Managers coordinate timing, approvals, and stakeholder communication.
- **Security:** Security Leads own security requirements and risk escalation; Engineering/Technical Leads and Developers implement controls and remediation with QA/Test Leads providing validation.
- **Measurement:** Data/Analytics Leads own measurement plans and data-quality checks; Product Managers interpret outcomes for prioritization; Developers and QA/Test Leads ensure reliable instrumentation and reporting.
- **Customer and support readiness:** Customer/Support Representatives surface customer impact and operational needs; Product Managers prioritize responses, and Engineering, QA/Testing, and Release/DevOps prepare fixes and rollout support.
- **Escalation:** Project Managers track unresolved delivery and cross-team risks and escalate through the established PM-to-Product Lead-to-Sponsor path; Security and release incidents follow the applicable security or incident runbook.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

