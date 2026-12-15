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

## Scrum Masters / Delivery Leads

### Role Summary
Scrum Masters and Delivery Leads facilitate team delivery, remove impediments, and improve flow across planning and execution activities.

### Responsibilities
- Facilitate sprint or iteration ceremonies and working agreements
- Remove team-level blockers and escalate cross-team dependencies
- Protect team focus and improve delivery predictability
- Coach the team on iterative planning and continuous improvement
- Monitor flow indicators and team health

### Goals
- Improve delivery flow and team effectiveness
- Resolve impediments without creating a delivery bottleneck
- Establish sustainable, predictable team rhythms

### Typical Communication
- Daily standups and sprint planning or review sessions
- Retrospectives and focused blocker-resolution discussions
- Delivery risk summaries for the Project Manager

### Interactions with Existing Roles
- Partners with the **Project Manager** on schedules, cross-team dependencies, and delivery risks.
- Works with **Developers** to understand capacity, impediments, and technical constraints.
- Collaborates with the **Product Manager** to keep backlog priorities clear and ready for delivery.
- Supports **stakeholders** by providing transparent delivery progress and identifying decisions needed.

---

## Business Analysts

### Role Summary
Business Analysts clarify business needs, translate stakeholder intent into testable requirements, and validate that delivered outcomes solve the intended problem.

### Responsibilities
- Elicit and document business needs and constraints
- Map current and target processes or workflows
- Refine requirements and acceptance criteria with delivery teams
- Analyze options and surface trade-offs
- Validate requirements and outcomes with stakeholders

### Goals
- Reduce ambiguity and rework
- Ensure requirements connect to measurable outcomes
- Improve traceability from stakeholder need to delivered capability

### Typical Communication
- Requirements workshops and stakeholder interviews
- Backlog refinement and acceptance-criteria reviews
- Process maps, user stories, and decision records

### Interactions with Existing Roles
- Works with the **Product Manager** to clarify outcomes, priorities, and success metrics.
- Partners with **Developers** to refine feasible implementation details and identify dependencies.
- Collaborates with **QA/Testing** personas to ensure requirements have observable acceptance criteria.
- Confirms needs and trade-offs with **stakeholders** and supports the **Project Manager** with scope clarification and impact analysis.

---

## UX / Product Designers

### Role Summary
UX and Product Designers turn user and business needs into accessible, usable product experiences and validate proposed solutions with users.

### Responsibilities
- Conduct user research and usability validation
- Create and maintain interaction designs and prototypes
- Define and document interaction and accessibility requirements
- Facilitate design reviews and incorporate feedback
- Partner with delivery teams on design feasibility and implementation

### Goals
- Improve usability and product adoption
- Maintain a consistent user experience
- Reduce delivery risk through early validation

### Typical Communication
- Design discovery and critique sessions
- Prototype and usability-test reviews
- Design specifications and handoff discussions

### Interactions with Existing Roles
- Partners with the **Product Manager** on problem framing, solution options, and success measures.
- Works with **Developers** on feasible implementation, design handoff, and visual or interaction edge cases.
- Collaborates with **QA/Testing** personas on usability and accessibility acceptance criteria.
- Presents findings and trade-offs to **stakeholders**, while coordinating scope and milestone impacts with the **Project Manager**.

---

## QA / Test Leads

### Role Summary
QA and Test Leads define quality strategy, ensure test coverage aligns with risk, and coordinate release-readiness decisions.

### Responsibilities
- Define test strategy, scope, coverage, and entry/exit criteria
- Coordinate automated, integration, and end-to-end testing
- Plan manual acceptance and exploratory testing
- Track defects and quality risks
- Verify that acceptance criteria are testable and meet the Definition of Done

### Goals
- Prevent defects and detect critical failures early
- Provide reliable quality signals for delivery decisions
- Maintain appropriate coverage without excessive test cycles

### Typical Communication
- Test planning and defect triage sessions
- Quality-risk updates and release-readiness reviews
- Automated test and coverage reports

### Interactions with Existing Roles
- Works with **Developers** on testability, test automation, defect reproduction, and resolution.
- Coordinates with the **Project Manager** on quality risks, milestones, and release scope.
- Partners with the **Product Manager** on acceptance criteria and release decisions.
- Collaborates with **Business Analysts** and **UX / Product Designers** to validate requirement and experience coverage.
- Reports quality status to **stakeholders** and aligns operational handoffs with the Release / DevOps Lead.

---

## Release / DevOps Leads

### Role Summary
Release and DevOps Leads establish repeatable deployment processes and prepare the team for safe, observable releases.

### Responsibilities
- Plan and automate build, deployment, and rollback processes
- Maintain release runbooks and deployment checklists
- Coordinate staging, smoke testing, and production verification
- Improve CI/CD reliability and deployment observability
- Assess operational readiness for release decisions

### Goals
- Reduce deployment risk and recovery time
- Improve release consistency and traceability
- Increase automation and production visibility

### Typical Communication
- Release planning and go/no-go reviews
- Deployment and rollback runbooks
- Incident, pipeline, and observability reports

### Interactions with Existing Roles
- Partners with **Developers** on CI/CD pipelines, infrastructure, and production telemetry.
- Coordinates with **QA / Test Leads** on smoke testing and release verification.
- Works with the **Project Manager** on deployment windows, readiness, communications, and rollback plans.
- Aligns security controls with the **Security / Compliance Lead** and supports the **Operations / Support Lead** with deployment details and monitoring.
- Provides release information to **stakeholders** and the **Product Manager** for decision-making and announcements.

---

## Security / Compliance Leads

### Role Summary
Security and Compliance Leads ensure that project decisions address security threats, required controls, privacy obligations, and applicable compliance expectations.

### Responsibilities
- Identify and assess security and compliance risks
- Define and review required controls and exceptions
- Guide threat modeling and secure implementation practices
- Coordinate security scanning and remediation priorities
- Support incident response and audit evidence

### Goals
- Reduce preventable security and compliance exposure
- Integrate risk controls without blocking delivery unnecessarily
- Improve traceability of exceptions and remediation

### Typical Communication
- Security and compliance reviews
- Threat models, control assessments, and exception records
- Incident-response coordination and audit summaries

### Interactions with Existing Roles
- Advises **Developers** and the **Release / DevOps Lead** on secure implementation, CI/CD controls, and remediation.
- Provides the **Project Manager** with risk, dependency, and approval information for planning.
- Partners with the **Product Manager** and **stakeholders** to evaluate compliance trade-offs and obtain needed approvals.
- Coordinates with **QA / Test Leads** on security test coverage and verifies operational response with the **Operations / Support Lead**.

---

## Operations / Support Leads

### Role Summary
Operations and Support Leads prepare users and support teams for production changes, triage operational issues, and feed customer-impact information back into delivery.

### Responsibilities
- Plan operational readiness, support documentation, and training
- Triage production issues and coordinate escalation
- Monitor support trends and recurring customer-impact patterns
- Provide customer and operational feedback for backlog prioritization
- Coordinate post-release verification and incident follow-up

### Goals
- Improve operational readiness and support experience
- Reduce time to diagnose and resolve production issues
- Ensure customer impact informs future improvements

### Typical Communication
- Support readiness reviews and incident updates
- Customer-impact summaries and feedback reports
- Operational handoffs and post-release retrospectives

### Interactions with Existing Roles
- Works with the **Release / DevOps Lead** on deployment readiness, monitoring, rollback, and incident escalation.
- Provides the **Product Manager** with customer-impact evidence for roadmap and backlog decisions.
- Coordinates release communications and operational risks with the **Project Manager**.
- Partners with **Developers** and **QA / Test Leads** on reproducible defects and validation of fixes.
- Keeps **stakeholders** informed about high-impact issues and supports the **Security / Compliance Lead** during relevant incidents.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

