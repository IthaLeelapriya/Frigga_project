# Phase 4: Product Requirements Document (PRD)

**Feature Name:** Interactive Blast-Radius & Change Impact Analyzer  
**Product:** CodeZero (`frigga.code0`) — AI-Native Engineering Workspace  
**Company:** Frigga Cloud Labs  
**Author:** Product Management Intern Applicant  
**Document Version:** 1.0 (Proposed Feature Specification)  
**Reference Codebase:** `spring-projects/spring-petclinic`

---

## 1. Product Overview

### 1.1 Feature Name
**Interactive Blast-Radius & Change Impact Analyzer** (Sidebar tool: `Impact` / Command: `CodeZero: Analyze Blast Radius`)

### 1.2 Product Background
CodeZero (`frigga.code0` v2.3.0) helps software engineers and CLI coding agents (`claude`, `codex`, `copilot`, `cursor-agent`, and OpenRouter models) understand multi-repository software before writing code. Today, CodeZero provides five primary tools in its VS Code workspace: **Git Tree**, **Graph** (global Code Graph), **Functions** (Feature Mapping), **Tasks** (Plans & execution modes: `Auto`, `Planned`, `Normal`, `Coffee`), and **Chat**. Its local engine uses `web-tree-sitter` / `@vscode/tree-sitter-wasm` and `sql.js` to index code locally while syncing only structural metadata to Frigga Cloud.

### 1.3 Problem Statement
While CodeZero's global **Code Graph** shows how an entire system connects and **Functions** traces individual features, developers preparing to modify a specific symbol, entity constraint, or file still lack an immediate, change-scoped **downstream impact preview**. Before editing code or approving an AI agent's `Planned` mode strategy, engineers must manually hunt for callers, affected unit/integration tests, HTML views, database schemas, and cross-repo consumers—leading to missed dependencies, broken builds, and time-consuming plan revisions.

### 1.4 Product Vision
Make **"What will this change affect?"** answerable in under two seconds directly inside CodeZero—combining local Tree-sitter call graphs, cross-repository Code Graph edges, test-coverage detection, and AI Plan Guard checks so neither humans nor coding agents ever edit blindly.

### 1.5 Objectives
1. **Prevent Pre-Edit Blind Spots:** Surface direct callers, cross-repo consumers, affected tests, and schema/template links before a line of code is modified.
2. **Strengthen `Planned` Mode Governance:** Automatically cross-check AI-generated implementation plans against computed blast-radius artifacts (*Plan Guard*).
3. **Preserve CodeZero's Privacy-First Architecture:** Perform all local symbol traversal on-device without uploading raw source code.

### 1.6 Scope (In-Scope for v1.0)
- On-demand Blast-Radius analysis from Editor context menu, Command Palette, CodeZero `Impact` panel, or Git Tree uncommitted diff.
- Target modes: **Symbol** (method/class/constant), **File**, and **Uncommitted Git Diff**.
- Depth selector (`1-Hop`, `2-Hop`, `Full Transitive` capped safely) and cross-repo toggle.
- 4-Tier Impact Tree (`Direct Callers`, `Cross-Repo / Inferred`, `Affected Test Suites`, `Schema / Views / Config`) + focused sub-graph visualization.
- One-click **Attach to Plan / Chat** and **Plan Guard Coverage Check** inside `Planned` mode.
- Markdown export of the impact report for PR descriptions.

### 1.7 Out-of-Scope (Deferred Beyond v1.0)
- Automatic runtime profiling or live APM telemetry ingestion from production servers.
- Automated execution of test suites during impact analysis (covered separately by Proposal 2: Coffee Mode Verification Gates).
- Full runtime bytecode/Spring AOP proxy simulation for dynamic reflection beyond explicit heuristic warnings.

---

## 2. User Research

### 2.1 Target Personas

| Persona | Profile | Core Goal | Key Frustration Today |
| :--- | :--- | :--- | :--- |
| **Aarav — Backend / Full-Stack Developer** | 2–5 yrs experience working across Spring Boot / microservice repos | Refactor domain logic safely without breaking endpoints or tests | IDE "Find All References" mixes production code, tests, and ignores SQL/Thymeleaf links |
| **Meera — Tech Lead / Senior Reviewer** | Reviews PRs and approves `Planned` mode AI tasks for a 6-person team | Verify an AI plan covers every downstream consumer before allowing edits | Must manually verify whether an AI plan forgot test suites or cross-repo contracts |
| **Rohan — New Engineer / Intern** | Onboarding onto an existing repo like `spring-petclinic` | Fix bugs or add small validations confidently on Day 1 | Afraid of breaking hidden dependencies (e.g., `PetValidator` vs. `schema.sql` vs. `PetControllerTests`) |

### 2.2 Developer Pain Points (Grounded in Spring PetClinic)
1. **Cross-Layer Coupling:** Changing `PetValidator.MAX_NAME_LENGTH` (`30`) or `Owner.getPet(String, boolean)` touches `PetController`, `PetValidatorTests`, `PetControllerTests`, `ClinicServiceTests`, `createOrUpdatePetForm.html`, and `db/{h2,mysql,postgres}/schema.sql` (`VARCHAR_IGNORECASE(30)`).
2. **Misleading Package Names:** In `spring-petclinic`, `src/test/java/.../service/ClinicServiceTests.java` tests `OwnerRepository` and `VetRepository` directly even though no `*Service` class exists in `src/main/java`. Developers and agents often miss or misclassify test impact.
3. **High-Fan-Out Noise:** Core base classes like `BaseEntity.getId()` are called everywhere; raw reference lists overwhelm users instead of prioritizing high-risk boundaries.

### 2.3 User Needs
- Instant visual distinction between **direct callers**, **tests**, **cross-repo consumers**, and **config/SQL/view links**.
- Clear warning when a modified symbol has **zero detected test coverage**.
- Seamless handoff from impact analysis into CodeZero Chat and `Planned` mode.

### 2.4 Assumptions
- Target local repositories are Git repositories parsed by CodeZero's local Tree-sitter indexer.
- Cross-repository blast-radius edges require the user to be signed into a Frigga Cloud organization with indexed peer repositories (local-only analysis still functions offline or unauthenticated).

---

## 3. User Stories

- **US-01:** As a **backend developer**, I want to right-click a method or constant (such as `PetValidator.MAX_NAME_LENGTH`) and run *Analyze Blast Radius*, so that I can see all callers, tests, and schema constraints before making an edit.
- **US-02:** As a **full-stack developer**, I want to run blast-radius analysis on my **uncommitted Git diff**, so that I can verify before committing whether I forgot to update a related test or template.
- **US-03:** As a **tech lead reviewing an AI plan in `Planned` mode**, I want CodeZero to compare the agent's proposed file list against the computed blast radius, so that I catch omitted files (such as `schema.sql` or `messages.properties`) before approving writes.
- **US-04:** As a **new engineer / intern**, I want affected items grouped into clear tiers with a risk badge and focused sub-graph, so that I am not overwhelmed by the entire repository's Code Graph.
- **US-05:** As a **developer using Claude Code or Copilot CLI via CodeZero**, I want to attach the blast-radius summary to my Chat prompt in one click, so that the coding agent updates all affected callers and tests in the first pass.
- **US-06:** As a **developer modifying a shared utility like `BaseEntity.getId()`**, I want high-fan-out results safely capped at 1-hop by default with package grouping, so that the UI stays responsive and readable.

---

## 4. Functional Requirements

| ID | Requirement Title | Description |
| :--- | :--- | :--- |
| **FR-01** | **Context Menu & Command Triggers** | System shall expose `CodeZero: Analyze Blast Radius` in the VS Code editor right-click menu, Command Palette (`codezero.tool.impact`), and `Files` / `Git Tree` context menus. |
| **FR-02** | **Three Target Modes** | Users shall be able to analyze: (a) a selected **Symbol** at cursor, (b) an entire **File**, or (c) current **Uncommitted Git Diff** hunks. |
| **FR-03** | **Traversal Depth & Scope Controls** | Users shall be able to toggle depth (`1-Hop`, `2-Hop` default, `Full Transitive` up to max cap) and toggle **Include Cross-Repo Edges** and **Include Tests & Configs/SQL**. |
| **FR-04** | **Four-Tier Impact Classification** | Results shall be grouped into four collapsible tiers: Tier 1 (Direct Code Callers), Tier 2 (Cross-Repo & Inferred Consumers), Tier 3 (Affected Test Suites), and Tier 4 (Schema, Views, Configs & Runtime Hints). |
| **FR-05** | **Risk Scoring & Coverage Gap Badge** | System shall compute a deterministic risk level (`LOW`, `MEDIUM`, `HIGH`) based on caller fan-out, cross-repo edges, and entity/schema involvement, and display an explicit **"No Covering Tests Detected"** badge when Tier 3 is empty. |
| **FR-06** | **Focused Sub-Graph Visualization** | Alongside the sidebar tree, users shall be able to open a focused sub-graph tab highlighting only the target node and its impacted tiers using color-coded solid (direct) and dashed (inferred/schema) edges. |
| **FR-07** | **Click-to-Navigate Evidence** | Clicking any item in the Impact Tree or sub-graph node shall open the exact file and line number in VS Code's editor. |
| **FR-08** | **Attach to Plan / Chat** | Users shall have a single-click **Attach to Plan / Chat** action that injects a structured, token-efficient summary of impacted files and symbols into the active CodeZero Chat turn. |
| **FR-09** | **Planned Mode "Plan Guard"** | When an agent generates a plan in `Planned` mode, CodeZero shall cross-check files modified in the plan against high-relevance blast-radius items and highlight unaddressed items (`⚠ Not in Plan`) with a **Revise Plan** button. |
| **FR-10** | **High-Fan-Out Guardrail** | If impacted nodes exceed `50` in graph view, the sub-graph shall auto-truncate to 1-Hop direct callers grouped by package/repo while offering a full collapsible list view. |
| **FR-11** | **Graceful Partial / Unindexed Mode** | If Frigga Cloud organization indexing is incomplete or offline, local AST blast-radius analysis shall still run and clearly indicate that cross-repo edges are unavailable. |
| **FR-12** | **Markdown Export** | Users shall be able to copy/export the blast-radius summary as clean Markdown for pull request descriptions or team reviews. |

---

## 5. Non-Functional Requirements

| Category | Requirement |
| :--- | :--- |
| **Performance** | Local 2-hop symbol blast-radius calculation shall complete in **≤ 1.5 seconds** for repositories up to 50,000 LOC (e.g., Spring PetClinic completes in `< 300 ms`); cross-repo backend merge shall complete in **≤ 3 seconds** under normal network conditions. |
| **Reliability** | Local AST errors in one file shall never crash the analyzer; partial results shall be returned with an explicit per-file parse warning. |
| **Security & Privacy** | Raw source code shall never leave the developer's machine during blast-radius analysis; cross-repo lookups shall transmit only symbol/repository identifiers over authenticated HTTPS (TLS 1.2+) using existing Frigga identity tokens. |
| **Scalability** | Local `sql.js` queries and graph rendering shall remain responsive up to 500 impacted nodes in list view and 50 rendered nodes in the interactive sub-graph canvas. |
| **Usability** | UI must adhere to VS Code theme tokens (dark/light/high-contrast), support keyboard shortcut trigger (`Ctrl+Alt+B`), and match existing CodeZero sidebar conventions (`Git Tree`, `Graph`, `Functions`, `Tasks`, `Chat`). |
| **Maintainability** | Language/framework heuristics (e.g., JUnit test matching, Spring/SQL/Thymeleaf hints) must be decoupled into modular adapters so new ecosystems (TypeScript, Python, Go) can be added independently. |

---

## 6. User Journey

1. **Discovery & Entry:** Rohan (a B.Tech intern) opens `spring-petclinic` in VS Code and opens the **CodeZero** sidebar. He is asked to change `PetValidator.MAX_NAME_LENGTH` from `30` to `20`.
2. **Triggering Analysis:** In `PetValidator.java` (line 36), Rohan highlights `MAX_NAME_LENGTH`, right-clicks, and selects **`CodeZero: Analyze Blast Radius`** (or presses `Ctrl+Alt+B`).
3. **Configuring Scope:** The CodeZero sidebar switches to the **Impact** view with `Symbol: PetValidator.MAX_NAME_LENGTH`, `2-Hop (Default)`, and both Cross-Repo and Tests/Configs toggles enabled.
4. **Inspecting Results:** Within 1 second, CodeZero displays a **HIGH RISK (9 impacted artifacts)** card:
   - *Tier 1:* `PetValidator.validate()`, `PetController.initPetBinder()`, `PetController.processCreationForm()`
   - *Tier 3:* `PetValidatorTests.java`, `PetControllerTests.java`, `ClinicServiceTests.java`
   - *Tier 4:* `db/{h2,mysql,postgres}/schema.sql`, `createOrUpdatePetForm.html`, `messages*.properties`
   Rohan opens the **Focused Sub-Graph** to visually trace how `PetValidator` connects to tests and `schema.sql`.
5. **Delegating Safely to AI (`Planned` Mode):** Rohan clicks **`Attach to Plan / Chat`**, switches Chat to `Planned` mode, and asks his coding agent to implement the length restriction.
6. **Plan Guard Review:** The agent drafts a 3-task plan updating `PetValidator.java` and tests, but **Plan Guard** flags `⚠ Not in Plan: db/{h2,mysql,postgres}/schema.sql` and `messages*.properties`. Rohan clicks **`Revise Plan (Include 2 Missing Items)`** before approving execution—preventing a mismatch between Java validation and SQL DDL.

---

## 7. Workflow Diagram

```mermaid
flowchart TD
    Start["Developer Opens Repo in VS Code + CodeZero"] --> Trigger["Trigger: Editor Right-Click / Impact Tab / Git Diff"]
    Trigger --> CheckIdx{"Local Tree-sitter Index Ready?"}
    CheckIdx -- "No" --> RunIdx["Build / Refresh Local sql.js AST Index"]
    RunIdx --> TraverseLocal
    CheckIdx -- "Yes" --> TraverseLocal["Traverse Local Callers, Tests & Config Heuristics (1-3 Hops)"]
    TraverseLocal --> CheckOrg{"Frigga Auth + Cross-Repo Enabled?"}
    CheckOrg -- "Yes" --> QueryOrg["Fetch Cross-Repo Edges from CodeZero Graph API"]
    CheckOrg -- "No (Offline/Local)" --> PartialFlag["Mark Cross-Repo Edges Unavailable"]
    QueryOrg --> MergeScore
    PartialFlag --> MergeScore["Merge Results, Deduplicate & Compute Risk Score"]
    MergeScore --> CapCheck{"Impacted Nodes > 50?"}
    CapCheck -- "Yes" --> Truncate["Cap Sub-Graph to 1-Hop + Package Grouping"]
    CapCheck -- "No" --> RenderUI["Render 4-Tier Impact Tree + Focused Sub-Graph"]
    Truncate --> RenderUI
    RenderUI --> NextStep{"Developer Action"}
    NextStep -- "Inspect Code" --> JumpEditor["Click Item -> Jump to File:Line"]
    NextStep -- "Plan Change" --> AttachPlan["Attach to Chat / Planned Mode -> Run Plan Guard"]
    AttachPlan --> PlanCheck{"All High-Risk Items Covered?"}
    PlanCheck -- "No" --> WarnUser["Highlight Missing Files + Offer 'Revise Plan'"]
    PlanCheck -- "Yes" --> Approve["Developer Approves Plan Safely"]
```

---

## 8. UI Wireframes *(Proposed Designs — Not Existing Screenshots)*

Low-fidelity interactive HTML/CSS wireframes were created to align visually with CodeZero's existing VS Code Activity Bar, dark theme, and five-in-one tool strip. Source HTML files are stored in [wireframes/](./wireframes/).

### 8.1 Main Feature Screen & Input Controls
- Shows the VS Code editor on `PetValidator.java` with the right-click context menu item **`CodeZero: Analyze Blast Radius`**, paired with the CodeZero sidebar's **Impact** panel (`Symbol` / `File` / `Git Diff` selector, hop depth control, toggles, and recent history).

![Proposed UI Wireframe 1: Main Screen and Input Controls](./assets/wf1_main_input.png)

### 8.2 Results Screen: 4-Tier Impact Tree & Focused Sub-Graph
- Displays the `HIGH RISK` summary banner, collapsible 4-tier breakdown (`Direct Code Callers`, `Cross-Repo / Inferred`, `Affected Test Suites`, `Schema, Views & Config`), focused sub-graph canvas with color-coded solid/dashed edges, and **`Attach to Plan / Chat`** / **`Export Markdown`** buttons.

![Proposed UI Wireframe 2: Results Screen and Focused Sub-Graph](./assets/wf2_results_graph.png)

### 8.3 Planned Mode Integration ("Plan Guard")
- Appears alongside `Planned` mode write-isolation: compares the AI agent's task list against high-relevance blast-radius artifacts and highlights omitted files (`db/{h2,mysql,postgres}/schema.sql`, `messages*.properties`) before the user clicks **`Approve & Execute Plan`**.

![Proposed UI Wireframe 3: Planned Mode Plan Guard](./assets/wf3_plan_guard.png)

### 8.4 Empty, Unindexed & High-Fan-Out Error States
- Covers three critical edge cases: (A) empty state with suggested entry points, (B) unindexed/branch-drift warning allowing local-only fallback, and (C) `> 50` node fan-out truncation on utility methods like `BaseEntity.getId()`.

![Proposed UI Wireframe 4: Empty, Unindexed, and Error States](./assets/wf4_states.png)

---

## 9. Technical Considerations *(Proposed Design)*

> **Note:** The architecture below is a **proposed extension design** built around publicly inspectable components in `frigga.code0` v2.3.0 (`web-tree-sitter`, `sql.js`, VS Code Webview panels, and CodeZero's agent/backend interfaces). It does not assert unpublished internal backend schemas.

### 9.1 Proposed Architecture & Required Components

```mermaid
flowchart TB
    subgraph VSCode["VS Code Extension Host (Local Machine)"]
        Trigger["Editor Context Menu / Impact Webview / Plan Guard UI"]
        Engine["Blast-Radius Engine (TypeScript)"]
        TS["Tree-sitter Local Parser & sql.js Symbol Store"]
        Heuristics["Test, Schema & Config Heuristic Matcher"]
        GitDiff["Local Git Diff Parser (Changed Hunks -> Symbols)"]
        Trigger --> Engine
        Engine --> TS
        Engine --> Heuristics
        Engine --> GitDiff
    end
    subgraph Cloud["Frigga Cloud (Optional Cross-Repo Enrichment)"]
        GraphAPI["CodeZero Org Graph Endpoint (Symbol IDs Only)"]
    end
    subgraph AgentLayer["Local Agent Turn (Chat / Planned Mode)"]
        ChatPayload["Compact Impact Checklist Attachment"]
    end
    Engine <-- "HTTPS (Symbol/Repo IDs, No Source Code)" --> GraphAPI
    Engine --> ChatPayload
```

### 9.2 APIs, Integrations & Data Flow
1. **Input Resolution:** Cursor position maps via `web-tree-sitter` node range to a fully qualified local symbol ID (or Git diff hunk line ranges map to modified function/field symbols).
2. **Local Graph Walk:** Iterative BFS (`1..N` hops) queries local `sql.js` symbol-reference tables to gather callers, subclasses, and imports.
3. **Test & Resource Heuristic Pass:** Scans `src/test/**` / `*.spec.*` / `*_test.*` imports and symbol tokens, plus lightweight matchers for `@Table` ↔ `schema.sql`, template view names, and `RuntimeHintsRegistrar`.
4. **Cross-Repo Query:** Sends `{ orgId, repoId, symbolQualifiedName, maxHops }` to CodeZero's backend Graph API (only if authenticated and cross-repo toggle is active) to append downstream cross-repo consumers.
5. **Plan Guard Hook:** Before displaying the `Approve Plan` button in `Planned` mode, extracts file paths from the agent's structured Tasks JSON and diffs them against Tier 1–4 high-relevance paths.

### 9.3 AI / LLM Considerations
- **Zero Extra LLM Call Needed for Analysis:** Core blast-radius computation is deterministic (AST + graph + heuristics), making it fast (`< 1.5s`), predictable, and free of LLM token cost.
- **Token-Efficient Agent Injection:** When attached to Chat/Plan, serialize only `{ symbol, riskLevel, tier1Callers[], missingTests[], schemaLinks[] }` (typically `< 600` tokens) rather than raw file contents, staying well within `code0.agent.helperTokenBudget`.

### 9.4 Security & Privacy
- Consistent with CodeZero's existing model, **source code stays local**. Only structural symbol identifiers are sent to Frigga servers when querying cross-repo edges.
- Uncommitted Git diff analysis runs 100% locally.

### 9.5 Technical Dependencies
- `@vscode/tree-sitter-wasm`, `web-tree-sitter`, and `sql.js` (already bundled in `frigga.code0` v2.3.0).
- VS Code Git Extension / local `git diff` CLI for diff-based targeting.
- CodeZero `Tasks` / `Planned` mode UI webview and `Chat` prompt-attachment pipeline.

---

## 10. Implementation Roadmap

| Milestone | Scope & Key Deliverables | Estimated Duration |
| :--- | :--- | :---: |
| **Milestone 1: Research & Design** | Validate user workflows across 3–5 multi-repo & monolith codebases (including Spring Boot, TypeScript); finalize 4-tier data schema, risk scoring rules, and high-fidelity UI specs. | **1.5 Weeks** |
| **Milestone 2: Core Local Engine** | Implement `BlastRadiusEngine` over `web-tree-sitter` + `sql.js` (Symbol, File, Git Diff modes), BFS hop limiter, high-fan-out cap, and Test/SQL/Config heuristic matchers. | **2.5 Weeks** |
| **Milestone 3: UI & Workflow Integration** | Build `Impact` sidebar webview, Focused Sub-Graph canvas, Editor context menu, **Attach to Plan / Chat**, and **Planned Mode Plan Guard**. Hook up cross-repo Graph API enrichment. | **2.5 Weeks** |
| **Milestone 4: Testing & Dogfooding** | Unit/integration tests in `vitest` (`smoke:indexer` parity), latency benchmarking on 50k+ LOC repos, internal dogfooding on Frigga & Spring PetClinic, UX polish. | **1.5 Weeks** |
| **Milestone 5: Beta Release & Feedback** | Ship behind feature flag / beta toggle in CodeZero minor release; track telemetry, collect post-analysis ratings, and tune false-positive/fan-out thresholds. | **2 Weeks** |
| **Total Estimated Timeline** | **End-to-End Delivery (Research to Beta Feedback)** | **10 Weeks** |

---

## 11. Success Metrics *(Proposed Targets — Not Measured Results)*

> **Disclaimer:** All targets below are **proposed KPI benchmarks** for post-launch evaluation and do not represent measured product telemetry.

| KPI | Definition | Proposed Target (60 Days Post-GA) |
| :--- | :--- | :--- |
| **Feature Adoption Rate** | % of weekly active CodeZero users running ≥ 2 blast-radius analyses/week | **≥ 40%** |
| **Plan Guard Catch Rate** | % of `Planned` mode reviews where Plan Guard flags ≥ 1 missed file/test that the user adds before approving | **≥ 25%** of flagged plans revised |
| **Pre-Edit Scoping Time** | Reduction in median time from opening a target file to starting an edit or approving a plan vs. manual reference search | **-35%** |
| **Post-Edit Regression Rate** | Reduction in mid-session agent retries or reverted diffs caused by missed callers/tests | **-25%** |
| **User Satisfaction (CSAT)** | In-panel quick rating ("Was this impact analysis accurate & helpful?") | **≥ 4.3 / 5.0** |
| **Latency SLA Compliance** | % of local 2-hop blast-radius runs completing in ≤ 1.5 seconds | **≥ 95%** |

---

## 12. Acceptance Criteria

### AC-01: Trigger & Target Selection
- **Given** a developer opens a Java/TS/Python file in an indexed workspace (e.g., `PetValidator.java`), **when** they right-click a symbol (`MAX_NAME_LENGTH`) and select `CodeZero: Analyze Blast Radius`, **then** the `Impact` panel opens within 500 ms with `Symbol` mode pre-selected and executes a 2-hop scan automatically.

### AC-02: 4-Tier Classification & Coverage Warning
- **Given** a symbol referenced by production code, unit tests, and SQL/view files, **when** analysis completes, **then** results appear grouped into Tiers 1–4 with clickable `file:line` links; **and if** zero test files reference the target, a visible **"No Covering Tests Detected"** warning badge is displayed.

### AC-03: Focused Sub-Graph & High Fan-Out Cap
- **Given** an analysis yields ≤ 50 impacted artifacts, **when** the user opens the Focused Sub-Graph view, **then** only the target and impacted nodes render with solid (direct) and dashed (inferred/schema) edges; **and if** results exceed 50 nodes (e.g., `BaseEntity.getId()`), the graph auto-caps to 1-Hop with a clear truncation banner and package-grouped list view.

### AC-04: Planned Mode "Plan Guard"
- **Given** a developer attached a blast-radius result to Chat in `Planned` mode and the agent outputs a task list omitting a Tier 1/3/4 file, **when** the Plan preview renders, **then** the Plan Guard panel highlights the omitted file(s) with `⚠ Not in Plan` and provides a one-click **`Revise Plan`** action before allowing execution.

### AC-05: Offline / Unindexed Graceful Fallback
- **Given** the user is offline or cross-repo indexing is incomplete, **when** Blast-Radius Analysis runs on a local file, **then** local Tiers 1, 3, and 4 still render cleanly alongside a non-blocking banner explaining that cross-repo Tier 2 edges are unavailable.
