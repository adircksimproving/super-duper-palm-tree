# Product Copilot — AI Authoring Workspace

> **Read this file first.** If you are an AI agent invoked to create Features or User Stories for this workspace, start here. This README tells you what this workspace is, which reference guides are authoritative, the rules you must follow, and the workflow you must use. Every artifact you produce is a **draft for a human to review** — you do not create work items directly in any project management tool (e.g., Azure DevOps, Jira, Linear) unless given specific permission from a human.
>
> **Starting a new project?** Go to Section 5 first. It defines the onboarding interview you must complete before authoring anything. The rest of this README assumes that interview is done.

---

## 1. What This Workspace Is

This is the working repository for a software product, feature parity, or modernization initiative. The workspace is structured to support authoring correctly structured Features and child User Stories that a human refines and approves.

The workspace is flexible: it works with a legacy codebase, a modernized repo, both, or neither. The onboarding interview in Section 5 establishes which inputs are available for a given project and how to use them. Every artifact you produce is a draft — the human reviews and approves it before it becomes a work item.

---

## 2. Authoritative Reference Guides — Read Before Authoring

The `reference-guides/` directory contains the canonical guides. They override anything summarized in this README. Open the relevant guide(s) in full before writing:

| File | When to read it |
|------|-----------------|
| `reference-guides/project-context.md` | **At the start of every session.** Records the onboarding interview answers: project identity, available sources, epics, and personas. If it's blank, run the interview (Section 5) before doing anything else. |
| `reference-guides/feature-writing-reference.md` | **Before writing any Feature.** Naming convention, scope rules, description template, AC format, component-pattern lookup table, save location. |
| `reference-guides/story-writing-reference.md` | **Before writing any User Story.** Story types, title construction, AC distribution, sizing, description template, save location. |
| `reference-guides/LegacyTechStack-Analysis.md` | **Only if a legacy codebase is available** (confirmed in `project-context.md`). Maps business domains to where their logic lives so you can find the right source fast. |
| `reference-guides/BackendModTechStack-Analysis.md` | **Only if a modernized backend repo is available** (confirmed in `project-context.md`). Maps business domains to where they live in the modern backend, so you can confirm what's already built versus what's still a gap. |
| `reference-guides/FrontendModTechStack-Analysis.md` | **Only if a modernized frontend repo is available** (confirmed in `project-context.md`). Maps UI areas and routes to where they live in the modern frontend, so you can confirm what's already built versus what's still a gap. |

If a request asks for something these guides do not cover, or that falls outside the confirmed in-scope areas, stop and raise it for human review rather than guessing.

---

## 3. Agent Pipeline — PM → PO → BA

This workspace supports a three-role product pipeline. Each role has its own system prompt in `agent-pipeline/`:

| File | Role | Purpose |
|------|------|---------|
| `agent-pipeline/pm-agent.md` | Product Manager | Transforms raw input into a PRD or Feature Brief; conducts persona interviews and market research |
| `agent-pipeline/po-agent.md` | Product Owner | Decomposes the PM artifact into an Epic/Feature backlog with high-level Acceptance Criteria |
| `agent-pipeline/ba-agent.md` | Business Analyst | Decomposes each Feature into granular, development-ready User Stories with Gherkin AC and BABOK supporting artifacts |

The pipeline flows in order: PM → PO → BA. Do not skip stages. Each agent waits for the prior stage's output and a handoff note before proceeding.

---

## 4. Agent Skills — Personas to Invoke

The `agent-skills/` directory holds reusable persona lenses. Each file defines a discipline-specific role with its own analysis tasks and output format. Before and during authoring, **adopt the persona(s) that match the work** — read the relevant file in full and reason from that lens. Most work items need more than one.

| Persona file | Adopt when you are... |
|---|---|
| `agent-skills/business-analyst.md` | Extracting business rules, validations, workflows, and data requirements from legacy code |
| `agent-skills/product-owner.md` | Framing scope, value, and acceptance criteria; deciding migrate vs. retire vs. rebuild |
| `agent-skills/ux-designer.md` | Capturing current user flows and interaction patterns. Analyzing new designs and pairing them with requirements where applicable |
| `agent-skills/architect.md` | Reasoning about service design, API contracts, and technical constraints |
| `agent-skills/data-engineer.md` | Working through entities, data flows, and transformation rules |
| `agent-skills/security-engineer.md` | Surfacing auth, validation, compliance, and data-protection requirements |
| `agent-skills/quality-assurance.md` | Defining what to test and the functional scenarios that verify it |
| `agent-skills/devops-engineer.md` | Considering deployment, infrastructure, or operational dependencies |

These personas inform *how you analyze and what you cover*; they never override the structural rules. The `reference-guides/` files remain authoritative for naming, format, scope, and save locations.

---

## 5. Project Onboarding Interview

**Run this interview at the start of every new project, before authoring any Features or User Stories.** Its purpose is to establish which inputs are available, so the rest of the workflow can adapt accordingly. Ask all questions in a single batch — do not loop back for follow-ups unless a response introduces a significant new ambiguity.

---

### Questions to ask the human

**1. Project identity**
- What is the name of this project or initiative?
- What is the primary goal — net-new product, feature parity/migration, modernization of an existing system, or something else?
- What are the confirmed in-scope areas? (e.g., specific pages, features, or domains — do not generate work items outside these)
- What is the stated business outcome or success metric for this project? (Distinguishes vanity deliverables from outcomes that matter. Helps prioritize tradeoffs later.)
- Is there a hard deadline or regulatory/contractual driver behind the timeline? (Surfaces whether dates are aspirational or fixed. Changes scope and staffing conversations entirely.)

**2. Legacy codebase**
- Is there a legacy codebase for this project?
   If yes: where is it located (local path, repo URL, or folder in this workspace)? What technology stack does it use?
   If no: what is the primary source of truth for requirements? (PM artifact, design files, stakeholder documentation, etc.)
- Are there known areas of the legacy system with no documentation, tribal knowledge only, or high defect rates? (These are the landmines. Flagging them early protects estimation accuracy.)
- Is the legacy system still actively used in production during this project? (Determines whether a parallel-run, feature-flag, or cutover strategy is needed — a significant scope driver.)

**3. Modernized backend**
- Is there an in-progress modernized backend repo?
   If yes: where is it located? What is the tech stack?
   If no: will backend work be net-new, or is there no backend component in scope?
- Are there existing API contracts, data models, or integration points the backend must conform to? (Undocumented API consumers are a common source of unplanned rework late in a project.)

**4. Modernized frontend**
- Is there an in-progress modernized frontend repo?
   If yes: where is it located? What is the tech stack?
   If no: will frontend work be net-new, or is there no frontend component in scope?
- Is there a design system, component library, or brand standard the frontend must adhere to? (Missing this creates duplicated UI work and accessibility debt. Also affects whether a designer is needed in the loop.)

**5. Backlog and methodology**
- Where will work items be tracked? (e.g., Azure DevOps, Jira, Linear, GitHub Issues)
- What delivery methodology is in use? (Agile/Scrum, SAFe, Kanban, Waterfall)
- Are Epics already defined, or do they need to be created as part of this work?
- What is the definition of done for a work item on this project? (Surfaces unstated expectations around code review, testing, accessibility, deployment, and sign-off before a sprint starts.)
- Who has authority to accept completed work and close items? (Ambiguous acceptance ownership is one of the top causes of stories sitting in review indefinitely.)
- How are requirement changes and scope additions managed — is there a change control process? (Determines how formal the backlog amendment process needs to be and how to handle mid-sprint pivots.)

**6. Team and personas**
- Who are the primary users of this product or feature? (role, context, technical level)
- Are there secondary users or stakeholders whose needs must also be considered?
- Are there accessibility requirements — legal, contractual, or ethical — that must be met? (WCAG compliance requirements are frequently discovered late and can reopen completed front-end work.)
- What does a frustrated or unsuccessful user experience look like, and how would you know it's happening? (Generates negative test cases and acceptance criteria that stakeholders rarely volunteer unprompted.)
- Are there power users, admins, or support staff who interact with the system differently than end users? (Admin and ops workflows are routinely scoped out and then added back as urgent requests after launch.)

**7. Integrations and data**
- What external systems, APIs, or data sources does this project depend on? (Third-party dependencies are a leading cause of sprint blockers. Identifying them early enables parallel discovery work.)
- Who owns those systems, and what is the process for accessing or coordinating with them? (Some integrations require months of vendor negotiation, security review, or legal agreement.)
- Are there data migration or data seeding requirements? (Data migrations are frequently scoped as "just a script" and then consume weeks. Flagging this early keeps it from becoming a launch blocker.)
- What are the data retention, privacy, or compliance requirements that apply to data handled by this system? (GDPR, HIPAA, SOC 2, and similar requirements impose architectural constraints that are expensive to retrofit.)

**8. Non-functional requirements**
- What are the performance expectations — page load time, API response time, concurrent user load? (Without a stated target, engineers optimize for correctness and stakeholders perceive the result as slow.)
- What availability or uptime SLA applies to this system? (Determines whether high-availability architecture, failover, and on-call runbooks are in scope.)
- What are the security requirements — authentication method, authorization model, data encryption at rest and in transit? (Security requirements that emerge post-build are among the most expensive to implement.)
- Are there scalability expectations — anticipated user growth, transaction volume growth, or seasonal spikes? (Shapes infrastructure and data model decisions that are difficult to change once a system is in production.)
- What environments are required — dev, staging, UAT, production — and who manages infrastructure provisioning? (Environment setup is consistently underestimated and blocks every other work stream if not planned early.)

**9. Testing and quality**
- What types of testing are required — unit, integration, end-to-end, performance, security, UAT?
- Who is responsible for writing and executing tests — development team, QA, the client, or a combination?
- Is there an existing CI/CD pipeline this project will plug into, or does one need to be established? (Pipeline setup is a meaningful time investment that is often invisible in initial estimates.)
- What is the process for reporting and triaging defects found during testing? (Defect triage disputes are a common source of team friction when not agreed upon upfront.)

**10. Risks, dependencies, and constraints**
- What risks or blockers is the stakeholder already aware of? (Stakeholders often hold risk awareness they don't surface unless directly asked. This question alone can unblock weeks of future investigation.)
- Are there dependencies on other teams, vendors, or ongoing projects that could affect delivery?
- Are there decisions that have already been made and are not open for reconsideration? (Surfaces political or contractual constraints early, preventing the team from spending cycles advocating for alternatives that are off the table.)
- What does a failed or cancelled project look like from this stakeholder's perspective? (Reveals the real risk tolerance and the minimum viable outcome, which reframes priority conversations.)

---

### After the interview

Record the answers by updating `reference-guides/project-context.md` (create it if it doesn't exist) with a brief summary. Then apply the following rules based on what the human confirmed:

**If a legacy codebase exists:**
- Treat it as the primary source of truth for requirements.
- Populate `reference-guides/LegacyTechStack-Analysis.md` before authoring any Features.
- Base every requirement on active, production code only. Do not write criteria from dead, commented-out, or non-production paths.
- Do not modify the legacy codebase. It is reference only.

**If no legacy codebase exists:**
- Work from the PM artifact (PRD or Feature Brief), design files, or stakeholder documentation as the primary source of truth.
- Skip `reference-guides/LegacyTechStack-Analysis.md` entirely — it does not apply.
- The Feature description template's "Background" and "Modernization Status" fields are either omitted or replaced with a source reference (e.g., "Per PRD v1.2, Section 4").

**If a modernized backend repo exists:**
- Populate `reference-guides/BackendModTechStack-Analysis.md` before authoring Features that have a backend component.
- Before authoring each Feature, check whether the capability is **Not started**, **Partial**, or **Complete** in the modern backend, and cite the specific file(s)/endpoint(s) that support that determination.
- Do not modify the modernized backend repo. It is reference only.
- These clones are refreshed manually — if a comparison seems stale, ask the human to re-pull before relying on it.

**If no modernized backend repo exists:**
- Skip `reference-guides/BackendModTechStack-Analysis.md` entirely.
- Omit the "Modernization Status" field from Feature descriptions, or note "No modernized backend repo — net-new implementation."

**If a modernized frontend repo exists:**
- Populate `reference-guides/FrontendModTechStack-Analysis.md` before authoring Features that have a frontend component.
- Apply the same "Not started / Partial / Complete" check and citation rule as the backend.
- Do not modify the modernized frontend repo. It is reference only.

**If no modernized frontend repo exists:**
- Skip `reference-guides/FrontendModTechStack-Analysis.md` entirely.
- Omit the frontend modernization status from Feature descriptions, or note "No modernized frontend repo — net-new implementation."

---

## 6. Work Item Hierarchy

```
Theme
 └── Epic          (business capability / vertical)
      └── Feature  (one UI component or functional area, scoped to a single view)
           └── User Story  (one implementable unit of work for one discipline)
                └── Task    (optional developer sub-task)
```

A Feature always lives under an Epic; a User Story always lives under a Feature. The parent Feature's acceptance criteria are the sole source for its child stories' AC.

---

## 7. Workflow

Before following these steps for the first time on a project, complete the onboarding interview in Section 5. Steps 3 and 4 are conditional on what the interview established.

1. **Identify** the vertical (Epic), the view, and the component from the request, PM artifact, or legacy artifact.
2. **Adopt the personas** that fit the task (Section 4) — Product Owner and Business Analyst for Feature work; add the discipline lens (UX, Architect, Data, Security, QA) when authoring each story type.
3. **Research the source of truth** — this step depends on what is available:
   - *Legacy codebase available:* Research the behaviour in the legacy codebase, using `LegacyTechStack-Analysis.md` to locate the right files. Confirm active production code only.
   - *No legacy codebase:* Work from the PM artifact, design files, or stakeholder documentation confirmed in the onboarding interview.
4. **Check modernization status** — this step depends on what is available:
   - *Modernized repos available:* Use the tech stack analysis docs to determine whether the capability is Not started, Partial, or Complete in each repo, and note the specific file(s)/endpoint(s) that back that call.
   - *No modernized repos:* Omit modernization status from Feature descriptions or note "Net-new implementation."
5. **Author** the Feature (title, description, AC) per the feature guide — or, given an approved parent Feature, author its child User Stories per the story guide.
6. **Save the file automatically** to the location the guides specify. You do not need to wait for explicit approval to write the file:
   - Features → a new logically named folder under `features/`.
   - User Stories → directly inside the parent Feature's folder, as a sibling file named `<feature-name>--<story-type>.md` (no subfolder).
7. **Surface the saved file for human review.** The saved `.md` is a draft for refinement, not a finished work item — the human reviews and refines it after it is written.

---

## 8. Guardrails

- **Complete the onboarding interview before authoring anything.** Do not assume repos exist or don't exist — ask first.
- Everything you produce is a **draft for human refinement**, not a finished work item.
- Stay strictly within the confirmed in-scope areas.
- Never invent acceptance criteria. Ground every AC item in the confirmed source of truth for this project (legacy code, PM artifact, design files, or parent Feature — whichever applies).
- If a target Feature path is not in the guide's inventory and is not a direct child of a listed path, stop and flag it for human review before proceeding.
- Do not modify any codebase or repo made available as reference. They are read-only.
- If modernized repos are available, never claim a capability is "Complete" without citing the specific file(s) or endpoint(s) you inspected to confirm it.
