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

## QA/Testing Lead

### Role Summary
QA/Testing Leads own the quality assurance strategy and acceptance validation for the project. They collaborate with developers and product teams to ensure features meet quality standards and acceptance criteria.

### Responsibilities
- Define test strategy (unit, integration, end-to-end, performance)
- Create and maintain test plans aligned with acceptance criteria
- Coordinate manual and automated testing efforts
- Validate acceptance criteria before features move to Done
- Report quality metrics and identify regression risks
- Escalate quality blockers and propose mitigation strategies

### Goals
- Ensure all features meet acceptance criteria and quality standards
- Reduce production defects through comprehensive testing
- Enable confident releases with clear quality evidence

### Typical Communication
- Sprint planning and backlog refinement sessions
- Test case documentation and quality reports
- Pre-release sign-offs and bug triage meetings

### Interaction with Other Roles
- **Developers:** Review acceptance criteria, provide test feedback, collaborate on testability improvements
- **Product Managers:** Clarify acceptance criteria and user-facing quality expectations
- **Project Managers:** Report quality metrics and flag quality-related risks

---

## Technical Lead / Architect

### Role Summary
Technical Leads provide architectural guidance, design direction, and technical risk identification. They ensure solutions are scalable, maintainable, and align with platform standards.

### Responsibilities
- Provide technical guidance and design review for complex features
- Identify technical risks and propose mitigation strategies
- Maintain alignment with platform standards and patterns
- Mentor developers and contribute to code quality
- Participate in capacity planning and technical estimation
- Advocate for technical debt paydown and refactoring initiatives

### Goals
- Deliver scalable, maintainable solutions
- Minimize technical risks and rework
- Foster a culture of continuous technical improvement

### Typical Communication
- Design review comments and architectural discussions
- Technical spike outcomes and risk registers
- Code reviews and mentoring

### Interaction with Other Roles
- **Developers:** Provide design guidance, code review feedback, and technical mentoring
- **Product Managers:** Discuss feasibility and technical trade-offs for feature requests
- **Project Managers:** Provide technical input on estimation, timeline risks, and technical dependencies

---

## Stakeholder / Sponsor

### Role Summary
Sponsors and key stakeholders provide business context, strategic direction, and approval authority. They ensure the project aligns with business goals and organizational priorities.

### Responsibilities
- Provide business context and strategic alignment
- Approve project charter, scope, and major changes
- Escalate and resolve business-level blockers
- Communicate project status to executive leadership
- Validate that project outcomes deliver intended business value
- Make prioritization decisions when trade-offs arise

### Goals
- Ensure project delivers measurable business value
- Maintain executive visibility and alignment
- Enable fast decision-making on scope and priority changes

### Typical Communication
- Project initiation and kickoff meetings
- Monthly or milestone-based stakeholder updates
- Escalation and approval gates

### Interaction with Other Roles
- **Project Managers:** Provide strategic direction, approve decisions, receive status updates
- **Product Managers:** Align on business goals and success metrics
- **Developers:** Communicate business impact and customer context (as appropriate)

---

## Scrum Master / Agile Coach

### Role Summary
Scrum Masters and Agile Coaches facilitate team processes, remove blockers, and help teams adopt and improve their agile practices. They enable self-organization and continuous improvement.

### Responsibilities
- Facilitate daily standups, sprint planning, reviews, and retrospectives
- Remove impediments and blockers that hinder team progress
- Coach the team on agile principles and practices
- Track sprint metrics and facilitate retrospective improvements
- Manage sprint board and ensure process adherence
- Advocate for team well-being and sustainable pace

### Goals
- Maximize team velocity and predictability
- Foster a culture of continuous improvement and psychological safety
- Enable the team to self-organize and make decisions
- Maintain consistent sprint execution and quality

### Typical Communication
- Daily standup facilitation
- Sprint planning and retrospective notes
- Velocity tracking and process improvement recommendations
- One-on-ones with team members as needed

### Interaction with Other Roles
- **Developers:** Remove technical blockers, facilitate collaboration, coach on best practices
- **Project Managers:** Provide velocity metrics, highlight process impediments, support schedule alignment
- **Product Managers:** Ensure product backlog is ready for sprints, collaborate on prioritization
- **Technical Leads:** Coordinate design discussions and support technical decision-making

---

## DevOps / Release Engineer

### Role Summary
DevOps and Release Engineers manage CI/CD pipelines, deployment processes, and production infrastructure. They enable rapid, reliable, and secure delivery of software.

### Responsibilities
- Design and maintain CI/CD pipelines and automation
- Manage deployment processes and release orchestration
- Monitor production infrastructure and performance
- Ensure security scanning and compliance in the deployment pipeline
- Create and maintain runbooks for deployment and incident response
- Coordinate rollback procedures and post-deployment verification
- Support infrastructure scaling and reliability

### Goals
- Enable frequent, reliable, and safe deployments
- Minimize deployment failures and incidents
- Maintain high availability and performance of production systems
- Reduce time-to-fix for critical issues

### Typical Communication
- Deployment coordination and status updates
- Release notes and deployment runbooks
- Infrastructure and performance dashboards
- Post-incident retrospectives and action items
- CI/CD pipeline improvements and automation documentation

### Interaction with Other Roles
- **Developers:** Support local development environments, provide deployment feedback, share CI/CD best practices
- **Project Managers:** Coordinate deployment windows, report on deployment readiness and infrastructure risks
- **QA/Testing Leads:** Enable automated testing in CI, provide production environment access for testing
- **Technical Leads:** Collaborate on infrastructure design and scalability strategies

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
