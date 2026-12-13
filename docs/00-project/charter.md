# IST AI ASSISTANT — Project Charter

Version 1.0 · Approved by the Project Owner · 13 December 2026

## 1. Document status
Labels: **Confirmed** (stated or approved by the Project Owner), **Proposed** (awaiting approval), **Assumed** (to be validated), **Pending** (not yet decided). Nothing described here has been implemented. The Project Owner approved the proposed scope, timeline, success criteria and governance on 13 December 2026. Assumed and Pending items remain open.

## 2. Background and problem statement
The IST science and engineering club has approximately 50–70 members. The working hypothesis is that project documentation, engineering assets, communication and task tracking are spread across disconnected tools, and that knowledge is lost when members leave. **Assumed:** these problems must be validated through member interviews before requirements are finalised.

## 3. Vision and objectives
To give the club one web platform where technical projects, tasks and knowledge are kept and passed on to future generations of members, with AI assistance.

| ID | Objective | Release |
|---|---|---|
| O1 | Centralise projects and their resources | v1.0 |
| O2 | Provide structured task tracking | v1.0 |
| O3 | Offer a basic general AI assistant | v1.0 |
| O4 | Keep the system maintainable and transferable to future members | v1.0 |
| O5 | Answer questions from internal documents, respecting permissions (RAG) | v1.1 |

## 4. Scope
**Confirmed:** web-first platform; scope is reduced to save time and cost. The allocation below is approved.

| Priority | Items |
|---|---|
| Must (v1.0) | Sign-in and basic roles; member invitation; project repository (metadata, documentation, links, limited file upload); task board with assignee, deadline and status |
| Should (v1.0) | Basic AI chat with usage limits; comments on projects and tasks |
| Could | Minimal dashboard; search filters |
| Later (v1.1+) | RAG knowledge assistant; AI workflow assistant; notifications |
| Out of scope | Real-time chat; mobile application; attendance; hardware, IoT and robotics integration; autonomous AI agents |

## 5. Stakeholders
| Stakeholder | Interest | Involvement |
|---|---|---|
| Project Owner | Product success, learning, portfolio evidence | Decides and develops |
| Club members (50–70) | Easy access to projects and tasks | Interviews, user testing |
| Club leadership (Assumed) | Oversight and continuity | Approval, adoption |
| Recruited developers and designer | Clear tasks, learning | Build and review |
| Future club generations | Maintainable system and documentation | Continue development |
| Advisor or sponsor (Pending) | Guidance, possible funding | To be identified |

## 6. Roles and responsibilities
The Project Owner is responsible for direction, planning, research and, initially, all development (**Confirmed**). After onboarding, contributors take frontend, backend, AI or design work, and every change is reviewed through a Pull Request. Individual contributions are recorded in GitHub.

## 7. Constraints and assumptions
**Confirmed constraints**
- Project Owner capacity: 10–15 hours per week.
- No hard deadline; the target is completion before May 2027.
- Hosting and AI budget is not set; cost must be minimised.
- Current skills: proficient in C++, basic HTML, no framework experience.

**Assumptions**
- At least one additional developer is productive from mid-February 2027, at about 8 hours per week.
- Members are willing to use a new tool alongside existing chat applications.
- Free or low-cost hosting tiers are sufficient for the first release.

## 8. Timeline and milestones
Target release: **30 April 2027**, about 20 weeks from 14 December 2026. Learning web development runs alongside weeks 1–9.

| Weeks | Dates | Milestone | Exit criterion |
|---|---|---|---|
| 1–2 | 14–27 Dec | M0 Setup | Repository, approved charter, board |
| 3–5 | 28 Dec–17 Jan | M1 Research and requirements | Interviews done, SRS approved |
| 6–7 | 18–31 Jan | M2 Design | Architecture, data model, prototype |
| 8–9 | 1–14 Feb | Buffer (Tet) and onboarding | Development environment works for all |
| 10–17 | 15 Feb–11 Apr | M3 MVP development | Must items pass acceptance tests |
| 18–19 | 12–25 Apr | M4 Testing and deployment | User acceptance testing complete |
| 20 | 26–30 Apr | M5 Release and report | v1.0 released, handover documents |

Recruitment starts in week 4. At the end of week 7, scope is re-evaluated against the confirmed team size. RAG moves to after v1.0.

**Effort check (rough estimate):** Must and Should work, including learning time, needs about 275–410 hours. The Project Owner alone has about 200–300 hours. One additional developer raises this to roughly 300–400 hours. The plan remains tight, and Should items are dropped first.

## 9. Success criteria
| Area | Target |
|---|---|
| Research | At least 10 member interviews before the SRS is approved |
| Delivery | All Must items pass acceptance tests by 30 April 2027 |
| Adoption | At least 20 members sign in; one real project team uses the system for two weeks |
| Quality | No open critical security or data-loss defects at release |
| Continuity | A new developer can run the system locally within one day using the documentation |
| Cost | Monthly cost stays within a cap to be approved |

## 10. Key risks
| Risk | Level | Response |
|---|---|---|
| Learning curve slows delivery | High | One simple stack; build a small practice application first |
| Recruitment fails or members leave | High | Keep Must scope achievable with minimal help |
| Low adoption | High | Interview early; test prototypes with members |
| Exams and Tet reduce capacity | Medium | Buffer weeks; two-week replanning |
| AI or storage costs grow | Medium | Spending cap, usage limits, prefer links for large files |
| Unauthorised data access | Medium | Role checks on the server; security tests |
| Knowledge lost at handover | Medium | Decision records, setup guide, named successor |

## 11. Budget
**Pending.** Keep fixed monthly cost as close to zero as practical, verify current free-tier limits before choosing providers, and set a hard spending limit on any paid AI service.

## 12. Governance and handover
- The Project Owner approves scope and technical decisions; significant ones are recorded as Architecture Decision Records.
- Code, documentation and service accounts belong to a club-controlled organisation, not only to one person.
- A software licence and contribution terms are agreed before new contributors join.

## 13. Open decisions
- Approval of this charter by a club representative.
- Technology stack and hosting, after research.
- AI provider and monthly spending cap.
- Interface and documentation language.
- Age range of users and the resulting consent and privacy requirements.
- Club advisor and official English club name. (Decided on 13 December 2026: a public repository under a club GitHub organisation, MIT licence.)

## 14. Approval
| Role | Name | Decision | Date |
|---|---|---|---|
| Project Owner | | Approved | 13 December 2026 |
| Club representative | | | |
