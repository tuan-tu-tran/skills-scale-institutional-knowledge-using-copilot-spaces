# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. Roles describe accountabilities and do not necessarily require separate people; one person may hold multiple roles when appropriate. For each project, make ownership explicit, especially for decisions, cross-team dependencies, and operational handoffs.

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

## Executive Sponsors

### Role Summary
Executive Sponsors provide senior-level sponsorship and help ensure a project remains aligned with organizational priorities.

### Responsibilities
- Confirm strategic alignment and support the project's business case
- Make or secure major funding, scope, and priority decisions within their authority
- Resolve escalations that cannot be settled by the Project Manager or Product Manager
- Help obtain organizational support and resources when needed

### Interactions with Other Roles
- Partner with the Product Manager on outcomes and strategic trade-offs
- Work with the Project Manager on major risks, escalations, and decision timing
- Align with stakeholders on sponsorship, approvals, and organizational impact

---

## Technical Leads / Architects

### Role Summary
Technical Leads / Architects guide technical direction and help the delivery team make sound, feasible, and maintainable implementation decisions.

### Responsibilities
- Define or communicate relevant architecture and technical standards
- Identify technical constraints, integration points, and risks
- Support feasibility analysis and technical estimates
- Coordinate technical decisions and mitigations across developers or teams

### Interactions with Other Roles
- Collaborate with the Product Manager on technical trade-offs affecting outcomes or scope
- Provide the Project Manager with technical dependencies, estimates, and risk updates
- Guide Developers through design and implementation decisions
- Coordinate with Security Partners and Release / Operations Owners on security and operational requirements

---

## UX / Design Leads

### Role Summary
UX / Design Leads shape the user experience and ensure that customer needs inform design decisions and validation.

### Responsibilities
- Translate user research and product goals into experience and interaction requirements
- Produce or coordinate designs and design guidance
- Identify usability risks and validate proposed experiences with users or stakeholders
- Ensure designs and acceptance criteria reflect accessibility and usability needs

### Interactions with Other Roles
- Work with the Product Manager to connect user needs, outcomes, and acceptance criteria
- Collaborate with Developers and Technical Leads on feasibility and implementation details
- Coordinate with QA/Testing on usability and experience validation
- Bring relevant user and stakeholder feedback into planning and reviews

---

## Release / Operations Owners

### Role Summary
Release / Operations Owners coordinate operational readiness and the safe deployment and verification of changes.

### Responsibilities
- Confirm release readiness, deployment steps, and operational handoffs
- Coordinate release timing, monitoring, and post-deployment verification
- Ensure rollback or mitigation plans are understood and actionable
- Surface operational risks and coordinate incident response with the appropriate on-call roles

### Interactions with Other Roles
- Coordinate with Developers and QA/Testing on build quality, release checks, and smoke tests
- Work with the Project Manager on release timing, dependencies, and stakeholder communications
- Partner with Security Partners on relevant release risks and controls
- Coordinate with Support / Customer Operations Representatives on support readiness and known issues

---

## Security Partners

### Role Summary
Security Partners advise project teams on security requirements and help ensure security risks and findings receive appropriate attention.

### Responsibilities
- Identify applicable security requirements and review relevant risks
- Advise on security scan findings, mitigations, and secure implementation practices
- Escalate material security concerns and coordinate with Security on-call for incidents
- Help ensure security considerations are included in planning and release readiness

### Interactions with Other Roles
- Work with Technical Leads and Developers on design, implementation, and mitigation options
- Inform the Project Manager and Product Manager of material risks, decisions, or schedule impacts
- Coordinate with Release / Operations Owners and Security on-call during release concerns or incidents

---

## Support / Customer Operations Representatives

### Role Summary
Support / Customer Operations Representatives bring customer-impact and supportability needs into delivery and prepare customer-facing teams for changes.

### Responsibilities
- Identify likely customer questions, support needs, and operational impacts
- Prepare support guidance and communicate known issues or changes
- Route customer feedback and post-release issues to the appropriate owners
- Share support trends that may inform prioritization or follow-up work

### Interactions with Other Roles
- Work with the Product Manager to convey customer needs and feedback
- Coordinate with the Project Manager on release communications and stakeholder updates
- Partner with Release / Operations Owners on support readiness and operational handoffs
- Collaborate with QA/Testing on customer-impacting scenarios and acceptance coverage

---

## Delivery Facilitators (Optional)

### Role Summary
Delivery Facilitators help teams run effective delivery ceremonies, surface impediments, and improve their working practices. This role may be combined with the Project Manager or another team role when appropriate.

### Responsibilities
- Facilitate planning, standups, reviews, and retrospectives as agreed by the team
- Help make blockers visible and support the team in resolving or escalating them
- Encourage continuous improvement and follow up on agreed process actions
- Support healthy collaboration without taking over product or delivery decisions

### Interactions with Other Roles
- Coordinate with the Project Manager on delivery cadence, impediments, and escalation
- Help the delivery team collaborate while leaving product priorities and outcomes with the Product Manager
- Work with the team to track retrospective actions and surface cross-team blockers to their owners

---

## Dependency Owners

### Role Summary
A Dependency Owner is a named accountability assigned to a person coordinating a specific cross-team or external dependency; it does not need to be a separate job title.

### Responsibilities
- Confirm the dependency, its owner, expected date, and impact on delivery
- Track status and communicate changes or risks early
- Coordinate decisions and follow-up with the supplying team or external partner
- Escalate delays or unresolved issues through the Project Manager and agreed governance path

### Interactions with Other Roles
- Keep the Project Manager informed so dependencies and impacts are visible in plans and status reporting
- Work with Technical Leads / Architects on technical or integration dependencies
- Coordinate with the Product Manager when a dependency affects scope, priority, or outcomes
- Communicate changes to affected teams and stakeholders with the Project Manager

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Assign named owners for roles and dependency responsibilities on each project; roles may be combined, but decision authority and handoffs should remain clear.
- Delivery Facilitator is optional, and Dependency Owner is an assigned accountability rather than necessarily a distinct position.

