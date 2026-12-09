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

## UX/Design Lead

### Role Summary
The UX/Design Lead represents customers during discovery and delivery. They own user research, interaction design, visual design, accessibility, and design acceptance criteria.

### Responsibilities
- Lead user research and translate insights into personas, journeys, and requirements
- Create and validate prototypes and interaction patterns
- Define accessibility and usability standards
- Establish design acceptance criteria with the Product Manager
- Review implemented experiences for design quality

### Goals
- Improve usability and accessibility
- Ensure the solution addresses validated customer needs
- Reduce design rework through early collaboration

### Interactions with Existing Roles
- Partners with the Product Manager to clarify outcomes and prioritize customer needs
- Works with Developers on feasibility, implementation, and design handoff
- Works with QA/Testing to define and validate usability and accessibility criteria
- Coordinates with Project Managers on design milestones and dependencies

---

## Technical Lead/Architect

### Role Summary
The Technical Lead/Architect guides technical direction and ensures that implementation approaches are feasible, maintainable, secure, and aligned with project constraints.

### Responsibilities
- Define architecture and integration approaches
- Lead technical design reviews and resolve trade-offs
- Identify technical risks, dependencies, and mitigations
- Support estimation and sequencing of complex work
- Establish implementation standards and mentor Developers

### Goals
- Deliver scalable, maintainable solutions
- Prevent avoidable integration and operational risks
- Improve technical consistency and decision quality

### Interactions with Existing Roles
- Advises the Product Manager and Project Manager on technical feasibility, delivery trade-offs, and dependencies
- Collaborates with Developers on design, implementation, and code reviews
- Coordinates with Security/Privacy Leads and Operations/SRE Leads on technical controls and operability
- Provides QA/Testing with technical context for test strategy and critical scenarios

---

## Product Owner or Backlog Owner

### Role Summary
A Product Owner or Backlog Owner maintains backlog readiness and translates approved product outcomes into clear, deliverable work. This role may be combined with the Product Manager on smaller projects.

### Responsibilities
- Refine backlog items and maintain prioritization
- Clarify requirements and acceptance criteria
- Resolve routine scope and priority questions with delivery teams
- Coordinate dependencies and stakeholder feedback
- Verify completed increments against intended outcomes

### Goals
- Keep work ready, ordered, and aligned with outcomes
- Improve feedback speed and decision clarity
- Reduce ambiguity and unplanned scope changes

### Interactions with Existing Roles
- Works from the Product Manager's vision, roadmap, and success metrics
- Collaborates with Developers and the Technical Lead on estimates and feasibility
- Partners with the UX/Design Lead on requirements and validated designs
- Provides QA/Testing with acceptance context and supports stakeholder reviews
- Coordinates with the Project Manager on scope, sequencing, and dependencies

---

## Data/Analytics Lead

### Role Summary
The Data/Analytics Lead ensures that success metrics, instrumentation, data quality, and evidence from the project are defined and actionable.

### Responsibilities
- Define measurement plans and key performance indicators
- Specify instrumentation and data-quality requirements
- Validate event implementation and reporting
- Analyze pilot or release results and communicate findings
- Recommend follow-up experiments or improvements

### Goals
- Enable reliable, data-informed decisions
- Close the loop between delivery and measured outcomes
- Improve the usefulness and accuracy of project metrics

### Interactions with Existing Roles
- Aligns success metrics and measurement approaches with the Product Manager
- Works with Developers to implement and validate instrumentation
- Collaborates with QA/Testing on data quality and analytics acceptance tests
- Shares findings with the Project Manager and stakeholders during reviews and retrospectives

---

## Security/Privacy Lead

### Role Summary
The Security/Privacy Lead identifies and reduces security, privacy, and compliance risks throughout the project lifecycle.

### Responsibilities
- Review threats, sensitive data flows, and regulatory requirements
- Define required security and privacy controls
- Coordinate security testing and issue remediation
- Confirm release readiness for applicable controls
- Support incident response and post-incident improvements

### Goals
- Reduce security and privacy exposure
- Embed controls early instead of adding them late
- Support safe, compliant delivery

### Interactions with Existing Roles
- Advises the Technical Lead and Developers on secure design and implementation
- Partners with QA/Testing on security testing and control validation
- Works with the Project Manager to manage risk, exceptions, and remediation deadlines
- Coordinates with the Product Manager and Operations/SRE Lead on release decisions and customer impact

---

## Operations/SRE or Release Owner

### Role Summary
The Operations/SRE or Release Owner owns operational readiness and coordinates safe deployments, monitoring, rollback, and post-release verification.

### Responsibilities
- Define availability, monitoring, alerting, and supportability requirements
- Plan and coordinate deployment and rollback procedures
- Validate smoke tests and post-deployment health
- Maintain runbooks and operational readiness documentation
- Coordinate incident response and remediation follow-up

### Goals
- Improve release reliability and recovery speed
- Make operational risks visible before deployment
- Ensure ownership for production health and support

### Interactions with Existing Roles
- Works with Developers and the Technical Lead on observability and deployment design
- Coordinates release checks with QA/Testing and the Project Manager
- Partners with the Security/Privacy Lead on operational controls and incident procedures
- Aligns communications and timing with the Product Manager and Customer Support/Success Representative

---

## Customer Support/Success Representative

### Role Summary
The Customer Support/Success Representative provides customer feedback, identifies support needs, and represents readiness for users and support teams.

### Responsibilities
- Share recurring customer issues and support trends
- Identify training, documentation, and enablement needs
- Prepare support content and escalation guidance
- Gather customer feedback after release
- Communicate known issues and mitigation plans

### Goals
- Improve customer readiness and adoption
- Reduce avoidable support volume and escalation
- Keep delivery connected to real customer impact

### Interactions with Existing Roles
- Supplies customer insights to the Product Manager and UX/Design Lead
- Partners with the Project Manager on communications and stakeholder readiness
- Coordinates launch materials and known issues with the Operations/SRE or Release Owner
- Gives QA/Testing and Developers feedback from real-world use

---

## Role Collaboration and Accountability

Roles may be combined in smaller projects, but one person should remain accountable for each critical decision or handoff. The Project Manager maintains the delivery plan and risk register; the Product Manager owns product outcomes and prioritization; and delivery, quality, security, operations, and customer-facing roles contribute the expertise needed to achieve those outcomes.

This role model should be applied flexibly:
- During initiation, the Product Manager and Project Manager align needs, outcomes, stakeholders, and risk ownership with relevant technical, design, data, security, and customer roles
- During planning, specialists help define acceptance criteria, estimates, dependencies, test strategies, measurement plans, and release requirements
- During execution, named roles review work, resolve trade-offs, maintain quality and operational readiness, and escalate blockers
- During release, the Operations/SRE or Release Owner coordinates deployment, with QA/Testing, the Security/Privacy Lead, and Customer Support/Success participating according to their responsibilities
- During retrospectives, role owners contribute evidence and improvement proposals so that action items receive clear owners and due dates

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
