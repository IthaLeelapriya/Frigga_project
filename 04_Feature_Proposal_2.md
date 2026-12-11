# Feature Proposal 2: Coffee Mode Verification Gates & Auto-Checkpoints

**Derived From:** Opportunity `OPP-02` ([02_Improvement_Opportunities.md](./02_Improvement_Opportunities.md))  
**Product:** CodeZero (`frigga.code0`) — Frigga Cloud Labs

---

## 1. Feature Title
**Coffee Mode Verification Gates & Auto-Checkpoints**

---

## 2. Problem Statement
**What CodeZero Already Supports:** CodeZero (`frigga.code0` v2.3.0) offers **Plans & Tasks** (`codezero.tool.tasks`) and **Coffee Mode**, which executes a pre-approved multi-task plan autonomously while enforcing safety guardrails that block destructive Git commands (`commit`, `push`, branch switch).

**The Gap:** Blocking `git commit` prevents repository history corruption, **but it does not prevent the agent from silently breaking compilation, tests, or code formatting during autonomous execution.** Currently, Coffee Mode runs subtasks sequentially without executing deterministic verification commands (unit tests, linters, compilers) as a gate between tasks or at completion.

---

## 3. Target Users
- **Primary:** Engineers running multi-step refactoring, test generation, or bug-fix plans in Coffee Mode across backend or full-stack repositories.
- **Secondary:** Teams with strict CI formatting/checkstyle rules who cannot afford broken builds from AI-generated diffs.

---

## 4. User Pain Points
1. **Cascading Build Failures While Away:** In Spring PetClinic, Maven enforces `spring-javaformat:validate` and `nohttp-checkstyle` during the `validate` phase alongside JUnit 5 `@WebMvcTest` and `@DataJpaTest` suites. If Task 1 introduces a formatting violation or breaks `OwnerControllerTests`, Tasks 2–4 keep building on a broken state.
2. **Painful Manual Cleanup:** When the developer returns from Coffee Mode, they face a large multi-file diff with mixed valid and broken changes and no automatic checkpoint before the failing subtask.
3. **Hesitation to Adopt Coffee Mode:** Because verification happens only *after* all tasks finish, risk-conscious engineers fall back to `Normal` mode and manually approve every edit, defeating Coffee Mode's productivity advantage.

---

## 5. Proposed Solution
Add **Verification Gates & Auto-Checkpoints** directly into CodeZero's Plans & Tasks and Coffee Mode configuration. Before starting a Coffee Mode run, the developer selects (or auto-detects from `pom.xml`/`package.json`/`build.gradle`) one or more local verification commands (e.g., compile, lint/format, targeted tests). Before each task starts, CodeZero creates a lightweight local Git snapshot checkpoint (`git stash create` / internal ref without altering commit history); after each task completes, CodeZero runs the Verification Gate. Passing gates advance to the next task; failing gates either trigger one bounded auto-fix retry or pause Coffee Mode with a one-click **Rollback to Last Green Checkpoint** button.

---

## 6. Key Functionalities
1. **Auto-Detected Verification Presets:** Reads `pom.xml`, `build.gradle`, or `package.json` to suggest ready-to-use commands (e.g., `./mvnw spring-javaformat:validate test-compile` or `./mvnw test -Dtest=OwnerControllerTests`).
2. **Per-Task vs. End-of-Plan Gate Modes:** Choose whether to run fast checks (lint/compile) after every subtask and full test suites at the end of the plan.
3. **Silent Local Checkpoints:** Captures pre-task working-tree state safely via non-intrusive Git refs/snapshots so developers never lose manual work.
4. **Bounded Auto-Repair & Safe Pause:** On gate failure, optionally gives the agent up to `N` (default `1`) self-repair turns with the exact compiler/test error output; if still failing, pauses Coffee Mode and surfaces a clear pass/fail report in `Tasks`.

---

## 7. User Workflow
```mermaid
flowchart TD
    A["Approve Plan in CodeZero Tasks"] --> B["Select Verification Gate (e.g., ./mvnw validate test)"]
    B --> C["Start Coffee Mode"]
    C --> D["Create Local Pre-Task Checkpoint"]
    D --> E["Agent Executes Subtask i"]
    E --> F["Run Verification Gate"]
    F -- "Pass" --> G{"More Subtasks?"}
    G -- "Yes" --> D
    G -- "No" --> H["Show Verified Green Summary Card"]
    F -- "Fail" --> I{"Auto-Fix Budget Left?"}
    I -- "Yes (1 retry)" --> E
    I -- "No" --> J["Pause Coffee Mode + Offer Rollback to Checkpoint"]
```

---

## 8. Expected Benefits
- **Verified Autonomous Output:** Developers return to code that compiles, passes style checks (`spring-javaformat`), and passes unit tests.
- **Higher Coffee Mode Adoption:** Reduces anxiety around stepping away during multi-file agent execution.
- **Zero Cascading Rework:** Catches breakage at the exact subtask where it occurred and makes recovery one click away.

---

## 9. Technical Considerations *(Proposed Design)*
- **Local Execution via VS Code Task/Child Process:** Verification commands execute strictly locally inside the workspace directory, respecting OS shells (PowerShell/bash) and Maven/Gradle wrappers (`./mvnw`, `mvnw.cmd`, `./gradlew`).
- **Non-Destructive Git Checkpoints:** Use `git write-tree` / `git commit-tree` or isolated shadow refs (`refs/codezero/checkpoints/...`) rather than mutating the user's `HEAD`, staging area, or visible `git stash` list.
- **Log Truncation for Agent Retries:** Extract only the relevant compiler error or failed JUnit assertion block before feeding failure logs back into the agent turn, preserving `code0.agent.helperTokenBudget`.

---

## 10. Dependencies
- CodeZero **Tasks** (`codezero.tool.tasks`) and Coffee Mode execution loop.
- Local Git binary & CodeZero's Git Workspace integration.
- Active workspace runtime/build tools (e.g., JDK 17 + Maven/Gradle for Spring PetClinic).

---

## 11. Risks and Limitations
- **Slow Test Suites:** Running full Testcontainers integration suites (`MySqlIntegrationTests`, `PostgresIntegrationTests`) after every subtask would stall Coffee Mode. *Mitigation:* Recommend fast unit/slice tests (`-Dtest=*Tests`) per task and full suites only as an end-of-plan gate.
- **Dirty Working Tree Conflicts:** If the developer edits files manually while Coffee Mode is running, checkpoint restoration must warn before overwriting concurrent manual edits.
- **Environment Prerequisites Missing:** If Docker or JDK is absent locally, gates fail for environmental reasons; pre-flight dry check mitigates false failures.

---

## 12. Success Metrics *(Proposed Targets)*
- **Coffee Mode Completion Rate:** `>= 80%` of Coffee Mode runs finish with passing build/test gates (vs. failing on manual post-run test).
- **Coffee Mode Usage Lift:** `+30%` increase in weekly Coffee Mode sessions per active user.
- **Rollback Recovery Time:** `< 10 seconds` to revert a failed subtask cleanly to the last green checkpoint.

---

## 13. Priority and Justification
- **Priority:** **P0 (Critical)**
- **Justification:** Coffee Mode is one of CodeZero's signature differentiators alongside `Planned` mode. Without deterministic verification gates, autonomous execution creates hidden technical debt whenever a repo has formatting plugins or strict unit tests like Spring PetClinic. Coupling Coffee Mode with automated verification and safe checkpoints directly converts a bold UX idea into enterprise-grade reliability.
