# Phase 2: 10 Product Improvement Opportunities for CodeZero

**Prepared by:** Product Management Intern Applicant  
**Product:** CodeZero (`frigga.code0`) — Frigga Cloud Labs  
**Reference Codebase:** `spring-projects/spring-petclinic`

---

## Prioritization Matrix (User Impact vs. Implementation Feasibility)

Every opportunity below was evaluated against **User Impact** (reduction in developer cognitive load, debugging risk, or onboarding/agent-execution errors) and **Implementation Feasibility** (alignment with CodeZero's existing local indexer, Code Graph, Feature Mapping, Git Tree, and VS Code sidebar architecture).

| ID | Feature Name | Focus Area | User Impact | Implementation Feasibility | Priority | Selected for Phase 3? |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **OPP-01** | **Interactive Blast-Radius & Change Impact Analyzer** | Change Impact Analysis | High | High | **P0** | **Yes (Proposal 1 — PRD)** |
| **OPP-02** | **Coffee Mode Verification Gates & Auto-Checkpoints** | Security & Reliability | High | High | **P0** | **Yes (Proposal 2)** |
| **OPP-03** | **Framework-Aware Polyglot Edge Resolver** | AI Context & Codebase Understanding | High | Medium | **P0** | **Yes (Proposal 3)** |
| **OPP-04** | **Guided Day-1 Onboarding Tour ("Architecture Digest")** | Developer Onboarding | High | High | **P1** | No |
| **OPP-05** | **Branch-Aware Delta Indexing & Drift Indicator** | AI Context Accuracy | High | Medium | **P1** | No |
| **OPP-06** | **Unified Agent CLI & Workspace Health Check Hub** | Developer Productivity | Medium | High | **P1** | No |
| **OPP-07** | **Feature-Scoped Git History & Regression Timeline** | Debugging & Code Navigation | Medium | High | **P1** | No |
| **OPP-08** | **Cross-Agent Context Snapshot & Handoff Bundle** | Collaboration & Productivity | Medium | High | **P1** | No |
| **OPP-09** | **Chat Context Budget & Attached Slice Inspector** | AI Context Accuracy | Medium | High | **P2** | No |
| **OPP-10** | **Sensitive File Guardrails & Agent Run Audit Log** | Security & Reliability | Medium | Medium | **P2** | No |

```mermaid
quadrantChart
    title CodeZero Opportunities Matrix
    x-axis "Lower Feasibility" --> "Higher Feasibility"
    y-axis "Lower Impact" --> "Higher Impact"
    quadrant-1 "P0: Quick High-Value Wins"
    quadrant-2 "P0: Strategic Bets"
    quadrant-3 "P2: Selective"
    quadrant-4 "P1: Tactical Wins"
    "OPP-01 Blast-Radius": [0.80, 0.90]
    "OPP-02 Coffee Gates": [0.83, 0.82]
    "OPP-03 Polyglot Edges": [0.50, 0.86]
    "OPP-04 Day-1 Tour": [0.78, 0.72]
    "OPP-05 Branch Delta": [0.46, 0.74]
    "OPP-06 Health Hub": [0.84, 0.58]
    "OPP-07 Feature Git": [0.72, 0.61]
    "OPP-08 Handoff": [0.76, 0.52]
    "OPP-09 Context UI": [0.80, 0.42]
    "OPP-10 Guardrails": [0.54, 0.46]
```

---

## Detailed Improvement Opportunities

### OPP-01: Interactive Blast-Radius & Change Impact Analyzer
- **Problem Statement:** CodeZero's Code Graph displays global structural connections and Feature Mapping traces individual features, but when a developer or coding agent is about to edit a specific symbol, schema column, or method, CodeZero does not automatically compute or visualize the exact downstream blast radius prior to editing.
- **Actual Developer Pain Point:** In Spring PetClinic, renaming or altering `Owner.getPet(String name, boolean ignoreNew)` or tightening `PetValidator` rules (`MAX_NAME_LENGTH = 30`) impacts `PetController`, `VisitController`, `OwnerTests`, `PetControllerTests`, `PetValidatorTests`, `schema.sql`, and Thymeleaf forms (`createOrUpdatePetForm.html`). Developers must manually run "Find All References" across Java, templates, and tests—and AI plans can still miss non-obvious test files or edge callers.
- **Proposed Solution:** Add an on-demand and pre-plan **Blast-Radius Analyzer** action (triggered from any symbol, file, Git diff, or `Planned` mode review) that traverses Code Graph edges and test/template links to render a tiered impact tree: (1) Direct Callers, (2) Indirect/Inferred Consumers & Templates, (3) Affected Test Suites, and (4) Schema/Config Dependencies, with an option to attach the verified blast radius directly to an AI implementation plan.
- **Expected User Benefit:** Prevents silent regressions, reduces manual reference-hunting before refactoring, and makes `Planned` mode reviews significantly faster and safer.
- **User Impact:** High
- **Implementation Feasibility:** High (builds directly on CodeZero's existing local indexer, Code Graph edges, and Plan workflow)
- **Priority:** **P0** *(Selected for Phase 3 Proposal 1 & Phase 4 Complete PRD)*

---

### OPP-02: Coffee Mode Verification Gates & Auto-Checkpoints
- **Problem Statement:** CodeZero's Coffee Mode executes multi-task approved plans autonomously while blocking destructive Git commands (`commit`, `push`, branch switch), but it does not run automated build, test, or formatting checks between tasks or before completing a run.
- **Actual Developer Pain Point:** Repositories like Spring PetClinic enforce strict formatting and build rules (`spring-javaformat:validate`, `nohttp-checkstyle`, JUnit 5 MockMvc & DataJpa tests). If an autonomous agent violates formatting in Task 1 or breaks `OwnerControllerTests` in Task 2, Coffee Mode continues through Tasks 3–5 on top of a broken build, forcing the developer to untangle cascading errors upon returning.
- **Proposed Solution:** Introduce configurable **Verification Gates** (`./mvnw test-compile`, `./mvnw checkstyle:check`, `./mvnw test`) attached to Plans and Coffee Mode, backed by automatic local Git stash/snapshot checkpoints before execution. If a gate fails, Coffee Mode pauses, logs the exact failure output against the offending subtask, and offers one-click rollback to the pre-task checkpoint or an agent auto-fix retry.
- **Expected User Benefit:** Turns Coffee Mode from "autonomous but hopeful" into "autonomous and verified," dramatically increasing developer trust for hands-off execution.
- **User Impact:** High
- **Implementation Feasibility:** High (uses VS Code task/terminal execution + local Git checkpoints already integrated in Git Tree)
- **Priority:** **P0** *(Selected for Phase 3 Proposal 2)*

---

### OPP-03: Framework-Aware Polyglot Edge Resolver (Templates, Configs & Schema Links)
- **Problem Statement:** CodeZero's Code Graph focuses on code-level imports/calls and inferred cross-service URLs, leaving implicit framework wiring across HTML templates, `.properties` files, annotations, and SQL schemas disconnected or invisible.
- **Actual Developer Pain Point:** In Spring PetClinic, key relationships are non-AST: `OwnerController.processCreationForm` maps to `owners/createOrUpdateOwnerForm.html`; `PetTypeFormatter` implicitly binds `PetType` values in `selectField.html`; `VetRepository` references `"vets"` cache defined in `CacheConfiguration`; `Owner.telephone` uses `{telephone.invalid}` in `messages*.properties`; and `Pet` constraints mirror `db/h2/schema.sql`. When these links are missing from the graph, Feature Mapping appears incomplete and AI agents overlook template or config updates.
- **Proposed Solution:** Build lightweight, pluggable framework edge extractors (starting with Spring MVC/Thymeleaf/JPA/Properties and common JS stacks) that emit typed **Framework Edges** (`renders-view`, `binds-config`, `maps-table`, `uses-i18n-key`) into the local Code Graph and Feature Mapping views.
- **Expected User Benefit:** Delivers complete end-to-end Feature Maps (from HTTP route → Controller → Entity → SQL table + HTML template) and significantly improves AI edit accuracy on full-stack tasks.
- **User Impact:** High
- **Implementation Feasibility:** Medium (requires framework-specific AST/regex/template parsers per ecosystem, rolled out incrementally)
- **Priority:** **P0** *(Selected for Phase 3 Proposal 3)*

---

### OPP-04: Guided Day-1 Onboarding Tour ("Architecture Digest")
- **Problem Statement:** New engineers and interns opening an unfamiliar repository in CodeZero still have to decide which files to inspect or what questions to ask in Chat before they understand the system's big picture.
- **Actual Developer Pain Point:** A third-year intern opening Spring PetClinic for the first time sees `service/ClinicServiceTests.java` in `src/test` and assumes a `service/` package exists in `src/main`, or struggles to locate where caching (`CacheConfiguration`), i18n (`WebConfiguration`), and DB initialization (`application.properties` + `db/*/schema.sql`) live without reading dozens of files manually.
- **Proposed Solution:** Add a **"Day-1 Onboarding Tour"** view inside the Understand panel that synthesizes the Code Graph, README, build files (`pom.xml`/`build.gradle`), and entry points into a 5–7 step interactive walkthrough with clickable file/line anchors and a `HEAD` freshness check.
- **Expected User Benefit:** Cuts new-developer ramp-up time on unfamiliar repositories and eliminates "blank-page syndrome" when first opening CodeZero.
- **User Impact:** High
- **Implementation Feasibility:** High (synthesizes already-indexed Code Graph + Feature Mapping metadata)
- **Priority:** **P1**

---

### OPP-05: Branch-Aware Delta Indexing & Drift Indicator
- **Problem Statement:** CodeZero builds the shared Code Graph by indexing the `main` branch of each repository, whereas developers and coding agents actively work inside local feature branches and uncommitted working trees.
- **Actual Developer Pain Point:** When a developer creates a new controller, refactors a repository method, or adds a microservice endpoint on a feature branch, the Code Graph and Feature Mapping still display the `main` branch structure. Developers cannot tell whether a graph edge is stale relative to their current branch.
- **Proposed Solution:** Maintain a lightweight local AST delta layer over the `main` index for the currently checked-out branch/working tree, visually badge modified/added/removed nodes in the Code Graph, and display a **"Branch Drift: X modified symbols"** status pill with one-click local re-index.
- **Expected User Benefit:** Prevents stale architectural assumptions during active branch development and keeps multi-repo context accurate without re-indexing the entire organization server-side.
- **User Impact:** High
- **Implementation Feasibility:** Medium (requires incremental local diff parsing merged over the base graph)
- **Priority:** **P1**

---

### OPP-06: Unified Agent CLI & Workspace Health Check Hub
- **Problem Statement:** CodeZero depends on external CLI coding agents (`claude`, `codex`, `copilot`, `cursor-agent`) on `PATH` and Frigga org authentication, yet setup failures currently surface only when prompts fail or inside raw VS Code Output logs (`View -> Output -> CodeZero`).
- **Actual Developer Pain Point:** As documented in CodeZero's own Troubleshooting guide, developers frequently hit `PATH` mismatches between their system terminal and VS Code, undetected `claude` binaries, missing org entitlements, or unindexed repos—wasting 15–30 minutes diagnosing why agent chat or AI feature naming will not run.
- **Proposed Solution:** Add a **"Workspace & Agent Health Check"** panel in the sidebar that automatically checks: (1) Frigga Auth & Org status, (2) Repo Indexing completeness, (3) Detected Agent CLIs (`claude`, `codex`, `copilot`, `cursor-agent`) within VS Code's exact runtime `PATH`, and provides copyable one-click remediation commands.
- **Expected User Benefit:** Dramatically reduces onboarding drop-off during first-time setup and eliminates silent configuration failures.
- **User Impact:** Medium
- **Implementation Feasibility:** High (lightweight local CLI probing + auth/index status checks)
- **Priority:** **P1**

---

### OPP-07: Feature-Scoped Git History & Regression Timeline
- **Problem Statement:** CodeZero separates visual Git history/blame (by repository or single file) from Feature Mapping (by product feature), forcing developers to stitch together cross-file commit history manually.
- **Actual Developer Pain Point:** When investigating why PetClinic's `PetController` includes `isDuplicatePetNameViolation()` alongside `owner.getPet()`, a developer has to run blame separately on `PetController.java`, `schema.sql`, and `PetControllerTests.java` to discover historical commits like `88e37c1` (PostgreSQL unique constraint fix) and `676db04` (persisted pet association fix).
- **Proposed Solution:** Add a **"Feature Timeline"** tab inside Feature Mapping that aggregates Git commits, PR references, and file blame across *all* files belonging to a traced feature, sorted chronologically.
- **Expected User Benefit:** Accelerates root-cause debugging and helps engineers understand *why* defensive checks exist before accidentally deleting them.
- **User Impact:** Medium
- **Implementation Feasibility:** High (combines existing Feature Mapping file lists with existing Git Tree commit queries)
- **Priority:** **P1**

---

### OPP-08: Cross-Agent Context Snapshot & Handoff Bundle
- **Problem Statement:** CodeZero allows switching between coding agents per conversation, but switching agents mid-task (e.g., hitting usage limits on Claude Code and moving to Copilot CLI) or sharing investigation context with a teammate loses accumulated decisions and pinned graph nodes.
- **Actual Developer Pain Point:** Developers hit rate limits or quota caps halfway through debugging a multi-file issue and must re-explain the architecture, rejected approaches, and target files from scratch to the next agent or colleague.
- **Proposed Solution:** Enable **"Export / Resume Context Snapshot"**—a deterministic, compact `.codezero/handoff.md` + JSON bundle capturing attached repos, pinned Feature Map paths, verified edges, current Plan/Task status, and open questions that can be injected seamlessly into a new agent conversation or shared in a PR/issue.
- **Expected User Benefit:** Preserves engineering momentum across agent switches, team handoffs, and multi-day tasks.
- **User Impact:** Medium
- **Implementation Feasibility:** High (serializes existing local session state + graph node references)
- **Priority:** **P1**

---

### OPP-09: Chat Context Budget & Attached Slice Inspector
- **Problem Statement:** CodeZero attaches structural graph context automatically to Chat prompts, but users cannot see which repositories, files, or graph slices were included or excluded before sending a prompt.
- **Actual Developer Pain Point:** Official troubleshooting advises users whose agent missed cross-repo context to "explicitly name the repository or feature in the prompt." Without transparency into what was attached, developers guess blindly and waste agent turns re-prompting.
- **Proposed Solution:** Display a compact, collapsible **"Attached Context"** bar above the Chat input showing the exact repos, Feature Map nodes, and estimated token weight included for the current prompt, with quick `+ Pin` / `× Exclude` controls.
- **Expected User Benefit:** Improves first-turn AI response accuracy, builds user trust in CodeZero's context engine, and prevents token bloat.
- **User Impact:** Medium
- **Implementation Feasibility:** High (surfaces existing context-attachment payload in the Chat UI)
- **Priority:** **P2**

---

### OPP-10: Sensitive File Guardrails & Agent Run Audit Log
- **Problem Statement:** While CodeZero keeps source code local during indexing, connected CLI agents read the local working tree directly and can access config files, credentials, or sensitive scripts unless manually constrained.
- **Actual Developer Pain Point:** In projects with `application-mysql.properties`, `docker-compose.yml`, `.env` files, or local database dumps, teams want confidence that autonomous agent turns (`Auto` / `Coffee` mode) will not read secret files or execute unexpected commands without an auditable trail.
- **Proposed Solution:** Support a `.codezeroignore` / secret-masking policy enforced in CodeZero's workspace context layer plus a local, read-only **Session Audit Log** recording every file touched, command requested, and guardrail triggered during an agent run.
- **Expected User Benefit:** Strengthens enterprise security posture and simplifies compliance review for teams adopting agentic workflows.
- **User Impact:** Medium
- **Implementation Feasibility:** Medium (audit logging is straightforward; strict read-blocking depends on individual external agent CLI hooks)
- **Priority:** **P2**
