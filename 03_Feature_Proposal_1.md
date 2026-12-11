# Feature Proposal 1: Interactive Blast-Radius & Change Impact Analyzer

**Derived From:** Opportunity `OPP-01` ([02_Improvement_Opportunities.md](./02_Improvement_Opportunities.md))  
**Product:** CodeZero (`frigga.code0`) — Frigga Cloud Labs  
**Target Role:** Primary Proposal Selected for Complete PRD ([06_Complete_PRD.md](./06_Complete_PRD.md))

---

## 1. Feature Title
**Interactive Blast-Radius & Change Impact Analyzer (Pre-Edit Impact Graph & Plan Guard)**

---

## 2. Problem Statement
**What CodeZero Already Supports:** CodeZero (`frigga.code0` v2.3.0) already provides a global **Code Graph** (`codezero.tool.codegraph`) with direct and inferred edges, **Functions / Feature Mapping** (`codezero.tool.tracing`) to trace product features, and **Plans & Tasks** (`codezero.tool.tasks`) with `Planned` mode write-isolation.

**The Gap:** When a developer—or an AI coding agent—prepares to modify a specific symbol, method signature, entity field, or validation rule, CodeZero has no dedicated **change-scoped impact analyzer** that computes the downstream blast radius *before* edits begin. Developers must manually interpret the global Code Graph, run IDE "Find All References," and separately check templates, tests, SQL scripts, and native-image hints to know what a change might break.

---

## 3. Target Users
- **Primary:** Backend & Full-Stack Software Engineers modifying shared domain models, APIs, or repositories across single or multi-repo workspaces.
- **Secondary:** Tech Leads & Code Reviewers evaluating `Planned` mode AI proposals before granting write approval.
- **Tertiary:** New Developers / Interns making their first bug fixes in an unfamiliar codebase without risking unintended side effects.

---

## 4. User Pain Points
1. **Incomplete Pre-Edit Visibility:** Standard IDE reference search shows direct Java call sites but does not organize impact by risk tier (e.g., separating production callers from `@WebMvcTest` mocks, Thymeleaf views, or cross-repo consumers).
2. **Spring PetClinic Example:** Suppose an engineer updates `Owner.getPet(String name, boolean ignoreNew)` or tightens `PetValidator.MAX_NAME_LENGTH` from `30` to `20`. That single change affects `PetController`, `OwnerTests`, `PetValidatorTests`, `db/{h2,mysql,postgres}/schema.sql` (`VARCHAR_IGNORECASE(30)`), and `createOrUpdatePetForm.html`. If an AI plan misses `schema.sql` or `PetValidatorTests`, tests fail or DB constraints drift.
3. **High Review Burden in `Planned` Mode:** Reviewing an AI-generated text plan requires trusting that the agent checked every affected downstream caller across all workspace repositories.

---

## 5. Proposed Solution
Introduce an **Interactive Blast-Radius & Change Impact Analyzer** integrated into CodeZero's Graph, Editor context menu, and `Planned` mode review flow. When a developer right-clicks a symbol/file (e.g., *"CodeZero: Analyze Blast Radius"*) or opens an AI Plan preview, CodeZero traverses local Tree-sitter AST call/reference graphs and organization Code Graph edges (plus test-file and config heuristics) to compute a **4-tier Impact Tree** with a risk score and an **"Attach Blast Radius to Plan / Chat"** action.

---

## 6. Key Functionalities
1. **Target Selector & Scope Controls:** Analyze impact for a method/class symbol, an entire file, or current uncommitted Git changes (`git diff`), with depth selector (1-hop, 2-hop, full transitive) and cross-repo toggle.
2. **Tiered Impact Breakdown:** Groups affected items into four clear categories:
   - *Tier 1 — Direct Code Callers & Subclasses* (e.g., `PetController.processCreationForm` calling `owner.getPet`).
   - *Tier 2 — Indirect / Inferred & Cross-Repo Consumers* (dashed edges from Code Graph).
   - *Tier 3 — Test Suites Covering Target* (e.g., `OwnerTests`, `PetControllerTests`, `ClinicServiceTests`), plus **Uncovered Target Warning** if zero tests match.
   - *Tier 4 — Config, Schema & Reflection Hints* (e.g., `PetClinicRuntimeHints`, `schema.sql`, `messages.properties`).
3. **Interactive Visual Highlighting:** Renders impacted nodes in a focused sub-graph (color-coded by risk tier) instead of the entire repository graph.
4. **Plan & Chat Injection:** One-click button to pass the structured blast-radius checklist into CodeZero Chat / `Planned` mode so the agent explicitly addresses every impacted file and test.

---

## 7. User Workflow
```mermaid
flowchart LR
    A["Select Symbol, File, or Git Diff"] --> B["Click 'Analyze Blast Radius'"]
    B --> C["CodeZero Traverses Local AST + Org Graph"]
    C --> D["View Tiered Impact Tree & Focused Sub-Graph"]
    D --> E{"Test Coverage or Cross-Repo Risk?"}
    E -- "Yes" --> F["Attach Impact Scope to Planned Mode / Chat"]
    E -- "Low Risk" --> G["Proceed with Edit Confidently"]
    F --> H["Review AI Plan Against Highlighted Impact Files"]
```

---

## 8. Expected Benefits
- **Fewer Regression Bugs:** Surfaces hidden callers, test suites, and cross-repo dependencies *before* code is changed.
- **Higher AI Plan Accuracy:** Constrains coding agents (`claude`, `codex`, `copilot`, `cursor-agent`, OpenRouter) with a deterministic impact list rather than probabilistic file guessing.
- **Faster Code & Plan Reviews:** Gives engineers an instant visual checklist to validate whether an AI plan touches everything it should.

---

## 9. Technical Considerations *(Proposed Design)*
- **Local Graph Traversal:** Leverage CodeZero's bundled `web-tree-sitter` / `@vscode/tree-sitter-wasm` and `sql.js` local index for 1–3 hop symbol resolution without uploading source code.
- **Cross-Repo Merge:** Query CodeZero's existing organization Code Graph backend for cross-repository callers linked to the target symbol or endpoint.
- **Risk Scoring Heuristic:** Deterministic scoring based on fan-out count, cross-repo edges, presence of `@Entity`/`@Table` or public API signatures, and absence of matching test references.
- **Test & Hint Mapping:** Match symbol/class names and package paths against `src/test/**` imports and reflection registries (e.g., `RuntimeHintsRegistrar` implementations).

---

## 10. Dependencies
- CodeZero local Tree-sitter AST index and `sql.js` symbol store (`frigga.code0` v2.3.0+).
- CodeZero organization Code Graph API for cross-repository edges.
- CodeZero Chat & Plans/Tasks payload pipeline to attach impact checklists to agent turns.

---

## 11. Risks and Limitations
- **Dynamic Dispatch & Reflection:** Java reflection, Spring AOP proxies, or runtime dependency injection may not appear as explicit AST calls; these must be clearly labeled as *Heuristic / Best-Effort* rather than guaranteed exhaustive.
- **Large Fan-Out Noise:** Utility classes (e.g., `BaseEntity.getId()`) can produce hundreds of callers; mitigated via default 2-hop cap, depth sliders, and grouping by package/repository.
- **Branch Drift:** Local uncommitted edits must be parsed incrementally so blast-radius results stay accurate on feature branches.

---

## 12. Success Metrics *(Proposed Targets)*
- **Adoption Rate:** `>= 40%` of active weekly CodeZero users run Blast-Radius Analysis at least twice per week within 60 days of launch.
- **Plan Revision Reduction:** `25%` reduction in mid-execution plan edits or aborted agent runs caused by missed dependencies.
- **Pre-Edit Time Savings:** `30%–40%` faster impact scoping compared to manual multi-file search before refactoring.
- **User Satisfaction:** `>= 4.3 / 5.0` helpfulness rating in post-feature feedback prompt.

---

## 13. Priority and Justification
- **Priority:** **P0 (Critical)**
- **Justification:** CodeZero's core brand promise is *"Understand your codebase before you change it."* Today, Code Graph answers *"How is the system connected?"*—but developers' most urgent pre-edit question is *"What will break if I change this?"* Implementing Blast-Radius Analysis delivers immediate, high-impact differentiation using infrastructure CodeZero already has locally and on its backend.
