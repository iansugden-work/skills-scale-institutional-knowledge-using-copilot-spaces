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
Scrum Masters or Delivery Leads help the team work effectively by facilitating its delivery practices and addressing impediments. They support the Project Manager's coordination work without taking ownership of project scope, budget, or stakeholder decisions.

### Responsibilities
- Facilitate agreed team ceremonies and keep them focused on their purpose
- Help the team identify and remove day-to-day impediments
- Make workflow bottlenecks visible and encourage continuous improvement
- Support a sustainable pace and clear team working agreements

### Interactions with Existing Roles
- Partner with the Project Manager on delivery risks, dependencies, and team-level blockers; the Project Manager remains accountable for the overall plan and escalations
- Work with Product Managers to keep refinement and planning aligned with priorities and ready backlog items
- Help Developers coordinate work and surface technical blockers without directing implementation choices
- Share delivery progress and impediments with stakeholders through the agreed reporting channels

### Typical Communication
- Team ceremonies, delivery-board updates, and blocker discussions
- Regular coordination with the Project Manager and Product Manager

---

## UX / Design Leads

### Role Summary
UX / Design Leads ensure that proposed solutions are understandable, accessible, and useful to customers.

### Responsibilities
- Plan and lead user research, journey mapping, and interaction design
- Translate customer needs and feedback into design insights and prototypes
- Define usability and accessibility considerations for features
- Validate designs with users and incorporate findings into iterations

### Interactions with Existing Roles
- Partner with Product Managers to shape problem statements, requirements, and acceptance criteria around user needs
- Collaborate with Developers early to assess feasibility and resolve design questions during implementation
- Work with QA/Testing to include usability and accessibility checks in test plans
- Share research findings and design decisions with Project Managers and stakeholders to inform planning and trade-offs

### Typical Communication
- Research readouts, design reviews, prototypes, and design specifications
- Ongoing collaboration with Product Managers, Developers, and QA/Testing

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads help teams define measurable outcomes and use trustworthy evidence to understand product and project performance.

### Responsibilities
- Refine success metrics with clear definitions, baselines, and targets
- Identify instrumentation and reporting needs, including data quality considerations
- Analyze results and communicate insights, limitations, and trends
- Help teams evaluate whether delivered changes achieved their intended outcomes

### Interactions with Existing Roles
- Work with Product Managers to connect product goals and hypotheses to measurable indicators
- Coordinate with Developers on instrumentation and data access requirements
- Partner with QA/Testing to verify that tracking events and reports behave as expected
- Provide Project Managers with metric updates for status reporting and help stakeholders interpret results

### Typical Communication
- Metric definitions, analytics plans, dashboards, and outcome reviews
- Regular check-ins with Product Managers and delivery teams

---

## Security Leads

### Role Summary
Security Leads guide teams in identifying and managing security risks across design, implementation, and operation.

### Responsibilities
- Help define security requirements and appropriate security controls
- Facilitate threat and risk assessment and track mitigation actions
- Advise on security-sensitive designs and changes
- Coordinate security incident response with the established security runbook and on-call team

### Interactions with Existing Roles
- Work with Product Managers to account for security requirements in scope and acceptance criteria
- Advise Developers on secure design and implementation and review changes when appropriate
- Coordinate security testing expectations with QA/Testing
- Record and communicate risks with the Project Manager, who tracks project-level impacts and escalations
- Advise stakeholders on security implications while following established incident communication paths

### Typical Communication
- Security reviews, risk-register updates, and incident-response channels
- Early design and planning discussions with Product Managers, Developers, and Project Managers

---

## Release / DevOps Leads

### Role Summary
Release / DevOps Leads enable reliable delivery through deployment automation, operational readiness, and clear release coordination.

### Responsibilities
- Maintain and improve deployment pipelines and release automation
- Define release readiness checks, deployment sequencing, and rollback procedures
- Coordinate environment and operational prerequisites for releases
- Monitor deployment health and communicate operational status

### Interactions with Existing Roles
- Coordinate release plans, windows, and dependencies with Project Managers
- Work with Developers to make services deployable and observable
- Partner with QA/Testing on staging environments, smoke tests, and release verification
- Align release scope and timing with Product Managers and communicate readiness or risks to stakeholders

### Typical Communication
- Release checklists, deployment plans, operational dashboards, and readiness updates
- Release coordination with Project Managers, Developers, and QA/Testing

---

## Customer Support / Operations Leads

### Role Summary
Customer Support / Operations Leads prepare customer-facing teams to support delivered work and bring operational and customer feedback back to the project team.

### Responsibilities
- Identify support impacts, common questions, and escalation needs before release
- Prepare or coordinate support documentation, training, and service procedures
- Validate operational readiness from the support team's perspective
- Summarize customer issues and operational trends for product and delivery teams

### Interactions with Existing Roles
- Work with Product Managers to share customer feedback and clarify expected product behavior
- Coordinate with Project Managers on support readiness, communications, and operational risks
- Collaborate with Developers and QA/Testing on issue triage, reproduction details, and verification of fixes
- Align customer-facing release information with stakeholders and the Release / DevOps Lead

### Typical Communication
- Support readiness reviews, knowledge-base updates, and incident or escalation channels
- Feedback loops with Product Managers and delivery teams after release

---

## Executive Sponsors / Decision Owners

### Role Summary
Executive Sponsors or Decision Owners provide strategic direction and make high-impact decisions that exceed the delivery team's delegated authority.

### Responsibilities
- Confirm strategic alignment and provide sponsorship for the initiative
- Resolve major priority, scope, funding, or resource trade-offs
- Make or delegate decisions at agreed project decision gates
- Review significant risks, outcomes, and escalations

### Interactions with Existing Roles
- Receive concise status, decision requests, and escalations from the Project Manager
- Align with Product Managers on expected business outcomes and priority trade-offs
- Consult relevant stakeholders and subject-matter leads before high-impact decisions
- Communicate decisions and constraints back through the Project Manager so the team can update plans and stakeholders consistently

### Typical Communication
- Decision logs, milestone reviews, and sponsor-level escalations
- Periodic updates and targeted decision requests from the Project Manager

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

