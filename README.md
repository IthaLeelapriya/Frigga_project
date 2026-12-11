# Frigga Cloud Labs — Product Management Intern Assignment

![Product](https://img.shields.io/badge/Product-CodeZero%20(frigga.code0)%20v2.3.0-2563eb)
![Extension Build](https://img.shields.io/badge/VS%20Code%201.148.0-Build%2048-1e293b)
![Exploration Repo](https://img.shields.io/badge/Repo-Spring%20PetClinic%20(Boot%204.2.0%20%7C%20Java%2017)-15803d)
![Validation Status](https://img.shields.io/badge/Live%20UI%20Tests-Pending%20Manual%20Login-d97706)

A structured Product Management evaluation of **CodeZero (`frigga.code0`)**, the AI-native engineering workspace built by **Frigga Cloud Labs**, grounded in source-level exploration of [`spring-projects/spring-petclinic`](https://github.com/spring-projects/spring-petclinic). This repository brings together product research, 10 prioritized improvement opportunities, three detailed feature proposals, a complete Product Requirements Document (PRD) with low-fidelity HTML/CSS UI wireframes, and a hands-on verification plan.

---

## Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Product and Repository Information](#2-product-and-repository-information)
- [3. Assignment Objectives](#3-assignment-objectives)
- [4. Complete Deliverables Overview](#4-complete-deliverables-overview)
- [5. Phase-Wise Assignment Breakdown](#5-phase-wise-assignment-breakdown)
- [6. Feature Proposals](#6-feature-proposals)
- [7. Selected Feature and Complete PRD](#7-selected-feature-and-complete-prd)
- [8. Wireframes and Visual Assets](#8-wireframes-and-visual-assets)
- [9. Product Evaluation and Key Findings](#9-product-evaluation-and-key-findings)
- [10. Pending Live CodeZero Validation](#10-pending-live-codezero-validation)
- [11. How to Review This Assignment](#11-how-to-review-this-assignment)
- [12. Final Product Recommendation](#12-final-product-recommendation)
- [13. Author and Assignment Context](#13-author-and-assignment-context)

---

## 1. Project Overview

**CodeZero (also stylized as Code0)** is a Visual Studio Code extension (`frigga.code0`) by **Frigga Cloud Labs** that serves as a pre-indexed, system-wide context and execution-control layer for software engineers and CLI-based coding agents. Instead of forcing coding assistants to discover architecture piecemeal during a prompt, CodeZero indexes repository structure locally, maps features and cross-repository edges into a unified Code Graph, embeds a visual Git workspace, and connects to developers' own agent CLIs (`claude`, `codex`, `copilot`, `cursor-agent`) or OpenRouter models.

This assignment evaluates CodeZero's current product experience against real-world Java/Spring engineering workflows in **`spring-projects/spring-petclinic`**, identifies high-leverage developer pain points, prioritizes 10 product opportunities, specifies three `P0` feature proposals, and delivers a complete PRD for the top-ranked proposal: **Interactive Blast-Radius & Change Impact Analyzer**.

> **Transparency Principle:** Verified local installation facts and source-code inspection findings are strictly separated from documentation-based research, architectural inferences, and live interactive CodeZero tests that remain pending manual authentication.

---

## 2. Product and Repository Information

| Category | Details |
| :--- | :--- |
| **Product Evaluated** | CodeZero / Code0 (`frigga.code0`) — AI-Native Engineering Workspace |
| **Official VS Code Marketplace** | https://marketplace.visualstudio.com/items?itemName=frigga.code0 |
| **Official Documentation** | https://www.frigga.cloud/docs/code0 |
| **Exploration Repository** | https://github.com/spring-projects/spring-petclinic |
| **CodeZero Version & Build** | `v2.3.0` (`build 48`, locally installed & verified) |
| **IDE Environment** | Visual Studio Code `1.148.0` (meets `>= 1.90.0` prerequisite) |
| **Exploration Stack** | Java `17`, Spring Boot `4.2.0`, Maven (`./mvnw`) & Gradle (`./gradlew`), Thymeleaf |
| **Databases Supported** | H2 (default), MySQL (`26.10` in Compose), PostgreSQL (`19.0` in Compose) |
| **Submission Repository** | https://github.com/IthaLeelapriya/Frigga_project |

---

## 3. Assignment Objectives

1. **Understand the Product:** Analyze CodeZero's core positioning, "Understand -> Plan -> Build" workflow, execution modes, and "Bring Your Own Agent" model.
2. **Explore the Developer Experience:** Ground product evaluation in a real multi-layer application (`spring-projects/spring-petclinic`) without modifying its original source code.
3. **Identify User Problems:** Pinpoint workflow gaps around change impact visibility, autonomous execution safety, framework wiring, onboarding, and branch drift.
4. **Evaluate Existing Features:** Review Code Graph, Feature Mapping, Git Tree, Multi-Repository Context, Chat, Plans & Tasks, Auto/Planned/Normal/Coffee modes, and v2.3.0 OpenRouter/agent settings.
5. **Discover Improvement Opportunities:** Build an impact-vs.-feasibility prioritized backlog of 10 concrete opportunities (`OPP-01` to `OPP-10`).
6. **Propose Product Solutions:** Author detailed feature proposals for the top three `P0` opportunities.
7. **Create a Complete PRD:** Deliver an implementation-ready PRD with functional/non-functional requirements, Mermaid diagrams, low-fidelity UI wireframes, milestones, KPIs, and acceptance criteria.

---

## 4. Complete Deliverables Overview

| # | Filename | Phase | Description | Direct GitHub Link |
| :-: | :--- | :--- | :--- | :--- |
| **1** | `01_Product_Experience_Report.md` | Phase 1 | CodeZero product analysis, Spring PetClinic architecture deep dive, strengths, and separated setup/research friction points | [View Report](https://github.com/IthaLeelapriya/Frigga_project/blob/main/01_Product_Experience_Report.md) |
| **2** | `02_Improvement_Opportunities.md` | Phase 2 | 10 product improvement opportunities (`OPP-01`–`OPP-10`) with Impact/Feasibility matrix and Mermaid quadrant chart | [View Opportunities](https://github.com/IthaLeelapriya/Frigga_project/blob/main/02_Improvement_Opportunities.md) |
| **3** | `03_Feature_Proposal_1.md` | Phase 3 | Proposal 1 (Selected for PRD): **Interactive Blast-Radius & Change Impact Analyzer** | [View Proposal 1](https://github.com/IthaLeelapriya/Frigga_project/blob/main/03_Feature_Proposal_1.md) |
| **4** | `04_Feature_Proposal_2.md` | Phase 3 | Proposal 2: **Coffee Mode Verification Gates & Auto-Checkpoints** | [View Proposal 2](https://github.com/IthaLeelapriya/Frigga_project/blob/main/04_Feature_Proposal_2.md) |
| **5** | `05_Feature_Proposal_3.md` | Phase 3 | Proposal 3: **Framework-Aware Polyglot Edge Resolver** | [View Proposal 3](https://github.com/IthaLeelapriya/Frigga_project/blob/main/05_Feature_Proposal_3.md) |
| **6** | `06_Complete_PRD.md` | Phase 4 | Full 12-section PRD for **Interactive Blast-Radius & Change Impact Analyzer** with Mermaid diagrams and UI wireframes | [View PRD](https://github.com/IthaLeelapriya/Frigga_project/blob/main/06_Complete_PRD.md) |
| **7** | `07_CodeZero_Usage_Reflection.md` | Phase 5 | Structured fill-in hands-on reflection template across 5 Spring PetClinic exploration categories | [View Reflection](https://github.com/IthaLeelapriya/Frigga_project/blob/main/07_CodeZero_Usage_Reflection.md) |
| **8** | `Frigga_PM_Assignment_Complete_Report.pdf` | Phase 6 | Unified 44-page publication-ready PDF combining all assignment documents, Mermaid diagrams, and wireframes | [View PDF](https://github.com/IthaLeelapriya/Frigga_project/blob/main/Frigga_PM_Assignment_Complete_Report.pdf) |
| **9** | `wireframes/` & `assets/` | Phase 4 & 6 | Four low-fidelity HTML/CSS wireframe source files and rendered PNG previews | [wireframes/](https://github.com/IthaLeelapriya/Frigga_project/tree/main/wireframes) · [assets/](https://github.com/IthaLeelapriya/Frigga_project/tree/main/assets) |

---

## 5. Phase-Wise Assignment Breakdown

### Phase 1: Product Experience Analysis ([`01_Product_Experience_Report.md`](./01_Product_Experience_Report.md))
- Documents CodeZero's product vision, target personas, sidebar tools (`Files`, `Settings`, `Session Usage`, `Git Tree`, `Graph`, `Functions`, `Tasks`, `Chat`), execution modes (`Auto`, `Planned`, `Normal`, `Coffee`), and v2.3.0 OpenRouter/CLI configuration.
- Maps the cloned `spring-petclinic` codebase directly from source: 4 vertical packages (`model`, `owner`, `vet`, `system`), repository-direct controllers (noting the absence of `*Service` classes in `src/main/java` despite `service/ClinicServiceTests.java` in `src/test`), 7 relational tables (`schema.sql`), `PetValidator`/`PetTypeFormatter`, Caffeine/JCache setup, GraalVM `PetClinicRuntimeHints`, and recent validation/constraint commits.

### Phase 2: Improvement Opportunities ([`02_Improvement_Opportunities.md`](./02_Improvement_Opportunities.md))
- Evaluates 10 targeted improvements (`OPP-01` to `OPP-10`) across Developer Productivity, Codebase Understanding, Dependency Tracking, Debugging, Onboarding, AI Context Accuracy, Change Impact Analysis, Code Navigation, Collaboration, and Security/Reliability.
- Prioritizes opportunities into `P0` (3 items), `P1` (5 items), and `P2` (2 items) using a User Impact vs. Implementation Feasibility matrix.

### Phase 3: Three Feature Proposals ([Proposal 1](./03_Feature_Proposal_1.md), [Proposal 2](./04_Feature_Proposal_2.md), [Proposal 3](./05_Feature_Proposal_3.md))
- Expands the top three `P0` opportunities (`OPP-01`, `OPP-02`, `OPP-03`) into 13-section product proposals covering gaps against existing CodeZero capabilities, developer workflows, technical dependencies, risks, and proposed KPIs.

### Phase 4: Complete Product Requirements Document ([`06_Complete_PRD.md`](./06_Complete_PRD.md))
- Translates Proposal 1 into a full engineering specification with 3 personas, 6 user stories, 12 functional requirements (`FR-01`–`FR-12`), 6 non-functional categories, a 10-week 5-milestone roadmap, proposed success targets, Gherkin acceptance criteria, Mermaid diagrams, and 4 low-fidelity UI wireframes.

### Phase 5: Practical Usage Reflection ([`07_CodeZero_Usage_Reflection.md`](./07_CodeZero_Usage_Reflection.md))
- Provides 5 pre-structured evaluation prompts and source-verified baselines for `spring-petclinic` so live CodeZero outputs and screenshots can be recorded honestly once manual authentication is completed.

---

## 6. Feature Proposals

| Proposal | Priority | Impact / Feasibility | Problem Addressed | Intended User Value |
| :--- | :---: | :---: | :--- | :--- |
| **1. Interactive Blast-Radius & Change Impact Analyzer** ([`03_Feature_Proposal_1.md`](./03_Feature_Proposal_1.md)) | **P0** | High / High | CodeZero's Code Graph shows global links, but developers lack a change-scoped downstream impact preview before modifying a symbol, entity, or diff. | Surfaces direct callers, cross-repo consumers, covering tests (or coverage gaps), and schema/view hints pre-edit; cross-checks AI plans in `Planned` mode. |
| **2. Coffee Mode Verification Gates & Auto-Checkpoints** ([`04_Feature_Proposal_2.md`](./04_Feature_Proposal_2.md)) | **P0** | High / High | Coffee Mode blocks `git commit`/`push`/branch switches, but does not run build, formatting (`spring-javaformat`), or test gates between autonomous subtasks. | Runs local compile/lint/test gates after subtasks with silent Git checkpoints and one-click rollback, turning Coffee Mode into verified autonomous execution. |
| **3. Framework-Aware Polyglot Edge Resolver** ([`05_Feature_Proposal_3.md`](./05_Feature_Proposal_3.md)) | **P0** | High / Medium | Static AST imports miss framework wiring across Thymeleaf views, `@Table` ↔ `schema.sql`, `@Cacheable` beans, and `messages*.properties`. | Adds typed framework edges (`renders-view`, `maps-table`, `binds-config`, `uses-i18n-key`) so Feature Mapping and AI context cover full-stack boundaries. |

---

## 7. Selected Feature and Complete PRD

**Selected Feature:** **Interactive Blast-Radius & Change Impact Analyzer** ([`06_Complete_PRD.md`](./06_Complete_PRD.md))

- **Problem Statement:** Engineers editing shared domain constraints or methods (such as `PetValidator.MAX_NAME_LENGTH` or `Owner.getPet(String, boolean)` in Spring PetClinic) cannot immediately see tiered downstream impact across callers, tests, templates, SQL schemas, and cross-repo consumers before editing or approving a `Planned` mode AI plan.
- **Target Users & Pain Points:** Built for backend/full-stack developers (Aarav), tech leads reviewing `Planned` mode tasks (Meera), and onboarding engineers/interns (Rohan) facing cross-layer coupling, misleading test package names (`ClinicServiceTests`), and high-fan-out noise (`BaseEntity.getId()`).
- **Product Goals:** (1) Prevent pre-edit blind spots, (2) strengthen `Planned` mode governance via **Plan Guard**, and (3) keep raw source code on-device while querying only structural IDs for cross-repo enrichment.
- **Functional & Non-Functional Requirements:**
  - **12 Functional Requirements (`FR-01`–`FR-12`):** Editor/Command triggers (`Ctrl+Alt+B`), 3 target modes (`Symbol`, `File`, `Uncommitted Git Diff`), traversal depth (`1-Hop`, `2-Hop`, `Full Transitive`) & cross-repo toggles, 4-tier impact tree, risk scoring + *"No Covering Tests Detected"* badge, focused sub-graph, click-to-navigate `file:line`, **Attach to Plan / Chat**, **Plan Guard** (`⚠ Not in Plan`), 50-node high-fan-out cap, offline fallback, and Markdown export.
  - **Non-Functional Targets:** `<= 1.5s` local 2-hop scan (`< 300ms` for PetClinic-scale repos), `<= 3s` cross-repo merge, graceful partial parse recovery, source-local privacy over HTTPS, and modular heuristic adapters.
- **User Workflow:**

```mermaid
flowchart LR
    A["Select Symbol, File, or Git Diff"] --> B["Analyze Blast Radius (Local AST + Org Graph)"]
    B --> C["Inspect 4-Tier Impact Tree & Focused Sub-Graph"]
    C --> D["Attach Checklist to Chat / Planned Mode"]
    D --> E["Plan Guard Flags Missing Files Before Approval"]
```

- **Roadmap, Proposed Metrics, Risks & Dependencies:**
  - **Implementation Roadmap:** 5 milestones totaling an estimated **10 weeks** (1.5w Research & Design -> 2.5w Core Local Engine -> 2.5w UI & Workflow Integration -> 1.5w Testing & Dogfooding -> 2w Beta Release & Feedback).
  - **Proposed KPI Targets *(not measured results)*:** `>= 40%` weekly active adoption, `>= 25%` of Plan Guard-flagged plans revised prior to approval, `-35%` pre-edit scoping time, `-25%` post-edit regression retries, `>= 4.3/5.0` CSAT, and `>= 95%` runs within the `<= 1.5s` local latency SLA.
  - **Risks & Dependencies:** Depends on bundled `web-tree-sitter`/`sql.js`, VS Code Git diff APIs, CodeZero `Tasks`/`Chat` pipelines, and org Graph API; dynamic reflection/Spring AOP proxies must be labeled as heuristic, and high fan-out capped cleanly.

---

## 8. Wireframes and Visual Assets

> **Important Label:** All UI screens below are **proposed low-fidelity design wireframes** created with HTML/CSS to match CodeZero's VS Code Activity Bar and dark theme. They are **not** existing CodeZero product screenshots or implemented UI.

| Wireframe | Purpose | HTML/CSS Source | Rendered PNG |
| :--- | :--- | :--- | :--- |
| **WF-1: Main Screen & Input Controls** | Editor context menu on `PetValidator.java` + sidebar `Impact` target/depth controls | [`wf1_main_input.html`](./wireframes/wf1_main_input.html) | [`wf1_main_input.png`](./assets/wf1_main_input.png) |
| **WF-2: Results Tree & Focused Sub-Graph** | `HIGH RISK` summary, 4-tier impact list, focused sub-graph canvas, and Plan/Chat attach actions | [`wf2_results_graph.html`](./wireframes/wf2_results_graph.html) | [`wf2_results_graph.png`](./assets/wf2_results_graph.png) |
| **WF-3: Planned Mode Plan Guard** | Side-by-side comparison of AI task plan vs. impacted artifacts flagging `schema.sql` & `messages*.properties` | [`wf3_plan_guard.html`](./wireframes/wf3_plan_guard.html) | [`wf3_plan_guard.png`](./assets/wf3_plan_guard.png) |
| **WF-4: Empty, Unindexed & Error States** | Empty target suggestions, unindexed/branch-drift fallback, and 50-node fan-out truncation on `BaseEntity.getId()` | [`wf4_states.html`](./wireframes/wf4_states.html) | [`wf4_states.png`](./assets/wf4_states.png) |

<details>
<summary>Preview All 4 Proposed Low-Fidelity UI Wireframes</summary>

#### Wireframe 1 — Main Screen & Input Controls (Proposed Design)
![Proposed UI Wireframe 1: Main Screen and Input Controls](./assets/wf1_main_input.png)

#### Wireframe 2 — Impact Results Tree & Focused Sub-Graph (Proposed Design)
![Proposed UI Wireframe 2: Results Screen and Focused Sub-Graph](./assets/wf2_results_graph.png)

#### Wireframe 3 — Planned Mode Integration / Plan Guard (Proposed Design)
![Proposed UI Wireframe 3: Planned Mode Plan Guard](./assets/wf3_plan_guard.png)

#### Wireframe 4 — Empty, Unindexed & High-Fan-Out States (Proposed Design)
![Proposed UI Wireframe 4: Empty, Unindexed, and Error States](./assets/wf4_states.png)

</details>

---

## 9. Product Evaluation and Key Findings

| Evidence Category | Key Findings |
| :--- | :--- |
| **Verified Observations** *(Local Setup & Source Code)* | • `frigga.code0` `v2.3.0` (`build 48`) installed cleanly on VS Code `1.148.0` alongside Node.js `v22.19.0`.<br>• Manifest (`package.json`) confirms local `web-tree-sitter` + `sql.js`, views (`Files`, `Settings`, `Session Usage`), tool commands (`Git Tree`, `Graph`, `Functions`, `Tasks`, `Chat`), and OpenRouter / CLI path settings.<br>• Local check confirmed `claude`, `codex`, `cursor-agent` are absent from `PATH` and `copilot.exe` is an unconfigured VS Code shim.<br>• `spring-petclinic` (`Spring Boot 4.2.0`, Java 17) uses repository-direct controllers (no `*Service` layer in `src/main/java`), custom `PetValidator` + `PetTypeFormatter`, `@Cacheable("vets")`, and `unique_owner_pet_name` DB constraints. |
| **Research-Based Findings** *(Official Docs & Marketplace)* | • CodeZero builds a pre-indexed cross-repo Code Graph (`main` branch), keeps source code local (syncing structural metadata), differentiates direct vs. inferred dashed edges with a **Verify** action, and supports `Auto`, `Planned` (write-isolated), `Normal`, and `Coffee` execution modes. |
| **Inferences** *(Analytical Synthesis)* | • Indexing `main` while agents read the local working tree can create graph drift on feature branches.<br>• Static AST graphs risk missing Spring/Thymeleaf/SQL/i18n wiring unless framework-aware edge extractors are added.<br>• Coffee Mode lacks documented deterministic build/test verification gates between subtasks. |
| **Untested Functionality** | • Live Code Graph rendering, Feature Mapping path tracing, Git Tree diff/blame UI, Context-Aware Chat turns, OpenRouter free-model routing, and `Auto`/`Planned`/`Coffee` execution behavior on `spring-petclinic`. |
| **Pending Manual Verification** | • Interactive Frigga Cloud OTP sign-in, organization selection, `spring-petclinic` indexing, and external agent CLI or OpenRouter key setup inside VS Code. |

---

## 10. Pending Live CodeZero Validation

Live interactive execution inside CodeZero could not be completed headlessly because **Frigga Cloud OTP authentication**, **organization selection**, **repository indexing**, and **external coding agent CLI / OpenRouter authentication** require manual sign-in inside VS Code.

To complete hands-on validation in [`07_CodeZero_Usage_Reflection.md`](./07_CodeZero_Usage_Reflection.md):

1. Open the cloned `spring-petclinic` repository in VS Code (`code "<path-to-spring-petclinic>"`).
2. Sign in via the **CodeZero** Activity Bar icon (OTP + organization selection) and add/index `spring-petclinic`.
3. Connect either **OpenRouter** (`CodeZero: Connect OpenRouter`) or an authenticated CLI (`claude`, `codex`, `copilot`, or `cursor-agent`).
4. Run the **5 pre-defined Spring PetClinic scenarios** and replace `[FILL IN: ...]` placeholders with genuine outputs and screenshots (also logging any real UI friction in Section 7.1 of `01_Product_Experience_Report.md`):
   - **Scenario 1 — Understanding the overall codebase:** Inspect package structure, repository-direct controllers, DB stack, and test setup.
   - **Scenario 2 — Identifying relationships between modules:** Trace `BaseEntity`/`Person`/`Owner`/`Pet`/`Visit` inheritance and cascade persistence via `OwnerRepository`.
   - **Scenario 3 — Tracing a particular application feature:** Trace `POST /owners/{ownerId}/pets/new` across `PetController`, `PetValidator`, `PetTypeFormatter`, `schema.sql`, and `createOrUpdatePetForm.html`.
   - **Scenario 4 — Understanding dependencies:** Inspect `pom.xml`/`build.gradle`, `@Cacheable("vets")` ↔ `CacheConfiguration`, and `PetClinicRuntimeHints`.
   - **Scenario 5 — Exploring Git history and development workflows:** Inspect recent hardening commits (`1fc12f5`, `500158f`, `f3c7483`, `3c7ab98`, `88e37c1`) and GitHub Actions CI workflows via **Git Tree**.

---

## 11. How to Review This Assignment

- **Quick Executive Read (Single File):** Open [`Frigga_PM_Assignment_Complete_Report.pdf`](./Frigga_PM_Assignment_Complete_Report.pdf) for the combined 44-page report with rendered Mermaid diagrams and embedded UI wireframes.
- **Recommended Markdown Reading Order:**
  1. [`01_Product_Experience_Report.md`](./01_Product_Experience_Report.md) — Understand the product baseline and Spring PetClinic exploration.
  2. [`02_Improvement_Opportunities.md`](./02_Improvement_Opportunities.md) — Review the 10 opportunities and prioritization matrix.
  3. [`03_Feature_Proposal_1.md`](./03_Feature_Proposal_1.md), [`04_Feature_Proposal_2.md`](./04_Feature_Proposal_2.md), [`05_Feature_Proposal_3.md`](./05_Feature_Proposal_3.md) — Evaluate the three `P0` feature proposals.
  4. [`06_Complete_PRD.md`](./06_Complete_PRD.md) — Review full requirements, architecture, roadmap, KPIs, and wireframes for the selected feature.
  5. [`07_CodeZero_Usage_Reflection.md`](./07_CodeZero_Usage_Reflection.md) — Review the hands-on validation checklist and pending test baselines.

---

## 12. Final Product Recommendation

CodeZero already establishes strong differentiation through pre-indexed multi-repo context, local-source privacy, `Planned` mode write-isolation, and agent-agnostic CLI/OpenRouter integration. To convert that structural context advantage into day-to-day engineering confidence, Frigga Cloud Labs should prioritize three complementary `P0` investments:

1. **Primary Roadmap Priority — Ship Interactive Blast-Radius & Change Impact Analyzer (`OPP-01`):** Turns CodeZero's passive Code Graph into active pre-edit protection and integrates **Plan Guard** into `Planned` mode so engineers and AI agents catch affected callers, missing tests, and schema/view constraints before editing.
2. **Next Core Reliability Layer — Add Coffee Mode Verification Gates & Auto-Checkpoints (`OPP-02`):** Pairs autonomous plan execution with local build/lint/test gates and non-destructive Git checkpoints.
3. **Foundational Context Multiplier — Build Framework-Aware Polyglot Edge Resolution (`OPP-03`):** Connects non-AST templates, SQL DDLs, configs, and i18n keys to strengthen Code Graph, Feature Mapping, and Blast-Radius accuracy across full-stack codebases.

---

## 13. Author and Assignment Context

- **Author:** Itha Leela Priya (`IthaLeelapriya`) — 3rd Year B.Tech Computer Science & Engineering (CSE) Student
- **Purpose:** Product Management Intern Assessment Submission for **Frigga Cloud Labs**
- **Scope Integrity:** Original `spring-projects/spring-petclinic` source files remain unmodified; all conceptual wireframes, proposed KPI targets, and pending live-test sections are explicitly labeled.
