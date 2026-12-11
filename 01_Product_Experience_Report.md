# Phase 1: Product Experience Report — CodeZero (`frigga.code0`) & Spring PetClinic Exploration

**Prepared by:** Product Management Intern Applicant (3rd Year B.Tech CSE)  
**Target Company:** Frigga Cloud Labs  
**Product Evaluated:** CodeZero (Code0) — AI-native Engineering Workspace (`frigga.code0`)  
**Exploration Codebase:** `spring-projects/spring-petclinic` (cloned locally, unmodified)  
**Product Links:** [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=frigga.code0) | [Official Documentation](https://www.frigga.cloud/docs/code0)

> **Environment & Transparency Note:** During this evaluation, **`frigga.code0` v2.3.0** (`CodeZero AI IDE`, build 48) was successfully installed and verified in local VS Code (`1.148.0`), along with Node.js `v22.19.0`. However, no supported external coding agent CLI (`claude`, `codex`, `copilot`, `cursor-agent`) is currently installed/authenticated on this machine (`copilot.exe` is an unconfigured VS Code shim), and interactive **Frigga Cloud sign-in (OTP + organization selection)** requires manual user authentication inside VS Code. Accordingly, CodeZero's capabilities below are grounded in official Frigga Cloud Labs documentation, the Visual Studio Marketplace listing, and the installed v2.3.0 extension manifest (`package.json` and `README.md`), while all Spring PetClinic findings are verified directly from the locally cloned repository. Section 6 explicitly separates **verified installation findings & pending hands-on UI tests** from **potential issues identified through product research**.

---

## 1. Product Overview

**CodeZero (also stylized as Code0)** is an AI-native software engineering workspace delivered as a Visual Studio Code extension (`frigga.code0`, requiring VS Code `1.90.0` or newer) by **Frigga Cloud Labs**.

Rather than acting as another standalone AI code-completion or chat plugin, CodeZero positions itself as a **pre-indexed, system-wide context and execution-control layer** inside VS Code. It indexes repositories into a structural knowledge graph, maps product features to exact code paths, integrates visual Git workflows, and feeds structured context into existing CLI-based coding agents (such as **Claude Code**, **OpenAI Codex**, **GitHub Copilot CLI**, and **Cursor Agent**) using the developer's own subscriptions and local working tree.

```mermaid
flowchart LR
    Dev["Developer in VS Code"] --> CZ["CodeZero Workspace Sidebar"]
    CZ --> Understand["Understand: Code Graph, Feature Mapping, Git Tree"]
    CZ --> Plan["Plan: Context-Aware Chat & Structured Tasks"]
    CZ --> Build["Build: Auto / Planned / Normal / Coffee Modes"]
    Build --> Agent["Local Agent CLI (Claude Code, Codex, Copilot, Cursor)"]
    Agent --> Repo["Local Working Tree & Multi-Repo Files"]
```

---

## 2. Product Objectives

Based on Frigga Cloud Labs' official documentation, CodeZero aims to achieve four core product objectives:

1. **Shift AI Context from Reactive to Pre-Indexed:** Eliminate the slow, token-heavy trial-and-error where coding agents search files ad hoc during a prompt by pre-building a cross-repository structural graph beforehand.
2. **Enable Multi-Repository Engineering Without Monorepo Migration:** Allow developers to work seamlessly across separate frontend, backend, and shared library repositories—even repositories not checked out locally—within one unified workspace.
3. **Keep Code Private While Bringing Your Own Agent:** Keep source code strictly on the developer's local machine (sending only structural metadata such as symbols, imports, and dependencies to Frigga servers) while working alongside existing agent CLIs without proxying prompts or credentials.
4. **Add Safety & Predictability to Agentic Coding:** Give engineers explicit visibility and control over AI edits through upfront planning, write-isolation (`Planned` mode), and bounded autonomous execution (`Coffee` mode).

---

## 3. Target Audience

CodeZero is designed for software engineers and technical teams working on non-trivial, multi-component codebases:

| Persona | Primary Needs | How CodeZero Helps |
| :--- | :--- | :--- |
| **Backend / Full-Stack Engineers** | Understand cross-service impacts before modifying APIs, schemas, or shared models | Cross-repo Code Graph with direct and inferred edges; Feature Mapping |
| **New Team Members / Interns** | Ramp up quickly on unfamiliar architectures and locate where features live | Feature tracing across files/modules and visual Git history/blame |
| **Engineering Leads & Architects** | Review AI-assisted implementation plans before code changes touch critical modules | `Planned` mode write-isolation, structured Plans & Tasks breakdown |
| **AI-Native Developers Using CLI Agents** | Reduce hallucinations and wasted tokens in Claude Code / Codex / Copilot CLI | Context-Aware Chat that attaches relevant system graph context automatically |

---

## 4. Existing Features & Capabilities

According to the official CodeZero documentation and VS Code Marketplace listing, CodeZero currently provides the following capabilities (grouped into its **"Understand → Plan → Build"** workflow and five-in-one sidebar):

### 4.1 Code Graph
- Builds a visual knowledge graph indexing modules, files, data layers, symbols, and dependencies across all repositories added to the workspace (even if not locally checked out).
- Distinguishes between **direct edges** (explicit imports and function calls) and **inferred edges** (cross-service calls or configuration-driven relationships shown as **dashed lines**).
- Includes a **Verify** action that instructs an agent (e.g., Claude Code) to inspect the underlying code and promote an inferred edge into a verified organization-wide fact.

### 4.2 Feature Mapping
- Complements the global Code Graph by zooming into a **single product feature** and tracing its end-to-end execution path across files, modules, and repository boundaries with file-and-line evidence.
- Supports AI-driven feature naming when a compatible coding agent (such as Claude Code) is connected.

### 4.3 Git Workspace (Git Tree)
- Embeds a visual Git interface directly inside the VS Code panel.
- Supports browsing repositories, active branches, commit graphs, working-tree diffs, stashes, and inline file history/blame across workspace repositories.
- Works independently of AI agent installation.

### 4.4 Multi-Repository Context
- Allows developers to add multiple repositories into a single workspace (`+` button) and indexes their `main` branches into a shared organization graph.
- Helps both humans and agents understand cross-repo dependencies without forcing a monorepo.

### 4.5 Context-Aware Chat
- Natural-language chat interface inside VS Code to explore architecture, ask codebase questions, and turn requests into implementation plans.
- Automatically attaches relevant structural context from the Code Graph so connected CLI agents make fewer guesses and consume fewer exploratory tokens.

### 4.6 Plans and Tasks
- Translates larger engineering requests into a structured implementation plan broken down into trackable **tasks and subtasks** before code edits begin.

### 4.7 Execution Modes (`Auto`, `Planned`, `Normal`, `Coffee Mode`)
- **Auto Mode (Default):** Automatically generates a plan when a task is large or ambiguous, or proceeds directly when the scope is simple.
- **Planned Mode:** Enforces strict write-isolation—the agent must create an implementation plan first and cannot modify any repository until the user explicitly approves it.
- **Normal Mode:** Skips upfront planning and asks for manual confirmation on every individual edit.
- **Coffee Mode:** Executes tasks in a pre-approved plan back-to-back without step-by-step interruptions, while enforcing safety guardrails that block destructive Git operations (committing, pushing, switching branches).

### 4.8 Agent Integration ("Bring Your Own Agent" & OpenRouter Support)
- Integrates with locally installed coding agent CLIs—**Claude Code (`claude`)**, **OpenAI Codex (`codex`)**, **GitHub Copilot CLI (`copilot`, requiring Node.js 20.19+ or 22.12+)**, and **Cursor (`cursor-agent`)**—allowing **per-conversation switching at turn boundaries** without replacing credentials.
- In v2.3.0, also supports **OpenRouter** integration (`code0.openrouter.connect`, `code0.openrouter.pasteKey`, defaulting to free models unless `code0.openrouter.showPaidModels` is enabled), plus configurable CLI paths (`code0.providerPaths`) and a multi-helper token cap (`code0.agent.helperTokenBudget`, default `2,000,000`).
- Repository browsing (`Files`), `Graph` (Code Graph), `Functions` (Feature Mapping), and `Git Tree` remain usable even without an agent CLI installed.
- **Local Engine Verification (v2.3.0 Manifest):** The installed extension bundles `web-tree-sitter` / `@vscode/tree-sitter-wasm` and `sql.js` for local AST parsing and workspace storage, and exposes `Files`, `Settings`, and `Session Usage` views inside the `CodeZero` Activity Bar container.

---

## 5. Deep-Dive Exploration: Spring PetClinic Repository

To evaluate how CodeZero applies to a realistic, production-styled codebase, the canonical **`spring-projects/spring-petclinic`** repository was cloned locally and inspected directly without modifying any source files.

### 5.1 Project Structure & Build System
- **Stack:** Java 17, **Spring Boot `4.2.0`**, Spring MVC, Spring Data JPA, Thymeleaf, Bean Validation (`jakarta.validation`), JCache + Caffeine, Bootstrap `5.3.9` & Font Awesome `4.7.0` (via WebJars + SCSS).
- **Dual Build Support:** Supports both **Maven** (`pom.xml`, `./mvnw`) and **Gradle** (`build.gradle`, `./gradlew`), enforcing code style and URL policies via `spring-javaformat-maven-plugin` (`0.0.48`) and `nohttp-checkstyle` (`12.3.1`).
- **Cloud-Native & Native Image Support:** Includes `PetClinicRuntimeHints.java` (GraalVM AOT hints), `docker-compose.yml` (MySQL 26.10 & PostgreSQL 19.0), Kubernetes manifests (`k8s/db.yml`, `k8s/petclinic.yml`), and GitHub Actions workflows (`.github/workflows/maven-build.yml`, `gradle-build.yml`, `deploy-and-test-cluster.yml`).

```
spring-petclinic/
├── src/main/java/org/springframework/samples/petclinic/
│   ├── PetClinicApplication.java          # Spring Boot entry point + @ImportRuntimeHints
│   ├── PetClinicRuntimeHints.java         # GraalVM native hints (db/*, messages/*, Thymeleaf)
│   ├── model/                             # Shared @MappedSuperclass base entities
│   │   ├── BaseEntity.java                # Integer id + isNew()
│   │   ├── NamedEntity.java               # name (@NotBlank)
│   │   └── Person.java                    # firstName, lastName (@NotBlank, max 30)
│   ├── owner/                             # Owner, Pet, PetType, Visit vertical slice
│   │   ├── OwnerController.java           # /owners/* CRUD, search, pagination
│   │   ├── PetController.java             # /owners/{ownerId}/pets/* + duplicate checks
│   │   ├── VisitController.java           # /owners/{ownerId}/pets/{petId}/visits/new
│   │   ├── Owner.java, Pet.java, PetType.java, Visit.java
│   │   ├── OwnerRepository.java, PetTypeRepository.java
│   │   ├── PetValidator.java, PetTypeFormatter.java
│   ├── vet/                               # Veterinarian directory & specialties slice
│   │   ├── VetController.java             # /vets.html (paginated UI) & /vets (JSON/XML)
│   │   ├── Vet.java, Specialty.java, Vets.java
│   │   └── VetRepository.java             # @Cacheable("vets")
│   └── system/                            # Cross-cutting web/cache/error config
│       ├── WelcomeController.java         # GET /
│       ├── CrashController.java           # GET /oups (intentional exception demo)
│       ├── CacheConfiguration.java        # JCache "vets" statistics setup
│       └── WebConfiguration.java          # SessionLocaleResolver (?lang=de, etc.)
├── src/main/resources/
│   ├── application.properties             # Default H2, open-in-view=false, batch_fetch_size=16
│   ├── db/{h2,mysql,postgres}/            # schema.sql + data.sql per DB vendor
│   ├── messages/                          # 11 locale property files (en, de, es, hi, ja, etc.)
│   └── templates/                         # Thymeleaf HTML views & reusable fragments
└── src/test/java/...                      # Unit, MockMvc, DataJpa, Integration & Concurrency tests
```

### 5.2 Key Architectural Observation: Repository-Direct Controllers (No Service Layer)
Unlike stereotypical Spring tutorials, **Spring PetClinic has no Service classes in `src/main/java`**. Instead, `OwnerController`, `PetController`, and `VisitController` inject `OwnerRepository` (and `PetTypeRepository`) directly, while `VetController` injects `VetRepository` directly. Interestingly, `src/test/java/.../service/ClinicServiceTests.java` still retains the historical `service` package name for `@DataJpaTest` integration tests—a subtle naming discrepancy that can confuse new developers or AI assistants making assumptions from folder names.

### 5.3 Models, Database Relationships & Constraints
The domain model spans 7 relational tables defined in `src/main/resources/db/h2/schema.sql` (and mirrored for MySQL/PostgreSQL):

```mermaid
erDiagram
    OWNERS ||--o{ PETS : "owns (owner_id, EAGER)"
    TYPES ||--o{ PETS : "categorizes (type_id)"
    PETS ||--o{ VISITS : "has (pet_id, EAGER)"
    VETS }o--o{ SPECIALTIES : "via vet_specialties"
```

Notable domain rules observed directly in source code:
- **Unique Pet Name per Owner:** `schema.sql` enforces `CONSTRAINT unique_owner_pet_name UNIQUE (owner_id, name)`. `PetController` checks duplicates in Java (`owner.getPet(...)`) *and* catches `DataIntegrityViolationException` via `isDuplicatePetNameViolation()` to guard against concurrent race conditions.
- **Validation Split:** `Owner` and `Visit` use Jakarta Bean Validation annotations (`@NotBlank`, `@Pattern(regexp = "\\d{10}")`, `@Size`), whereas `Pet` relies on a custom Spring `PetValidator` bound via `@InitBinder("pet")` plus `PetTypeFormatter` for string-to-`PetType` conversion.
- **Performance & Fetching Decisions:** `application.properties` explicitly sets `spring.jpa.open-in-view=false` and `hibernate.default_batch_fetch_size=16`, while `Owner.pets` and `Pet.visits` use `FetchType.EAGER`. Meanwhile, `VetRepository.findAll()` uses `@Cacheable("vets")` backed by Caffeine/JCache.

### 5.4 Application Workflows
1. **Owner Search & Pagination (`OwnerController`):** `GET /owners` searches by `lastName` prefix (`findByLastNameStartingWith`, page size 5). Out-of-bounds pages redirect to page 1; 0 matches re-render `findOwners`; 1 match redirects directly to `/owners/{ownerId}`; multiple matches render `ownersList`.
2. **Pet Creation/Editing (`PetController`):** Uses `@ModelAttribute` pre-loading, `WebDataBinder` field allow-lists (`setAllowedFields`) to prevent mass-assignment, future birth-date rejection, and `saveAndFlush`.
3. **Visit Booking (`VisitController`):** Enforces `visit.getDate().isAfter(LocalDate.now())` (tomorrow or later) and appends the `Visit` through `owner.addVisit(petId, visit)`.
4. **Vet Directory (`VetController`):** Serves both Thymeleaf HTML (`/vets.html`, paginated) and JSON/XML REST representation (`/vets` returning `Vets` wrapper with `@XmlRootElement`).

### 5.5 Testing Structure & Recent Development Workflow
- **Tests:** Covers MockMvc slice tests (`OwnerControllerTests`, `PetControllerTests`, `VisitControllerTests`, `VetControllerTests`), JPA integration (`ClinicServiceTests`), full-stack integration (`PetClinicIntegrationTests`, `MySqlIntegrationTests` via Testcontainers, `PostgresIntegrationTests` via Docker Compose), concurrency (`PetClinicConcurrencyTests`), localization consistency (`I18nPropertiesSyncTest`), and load testing (`src/test/jmeter/petclinic_test_plan.jmx`).
- **Recent Git History:** Recent commits show active hardening around validation and edge cases—for example, `500158f` (out-of-bounds pagination redirect), `f3c7483` (visit description length), `3c7ab98` (prevent HTTP 500 on city/address overflow), `88e37c1` (PostgreSQL `unique_owner_pet_name` fix), and `1fc12f5` (Spring Boot 4.2.0 upgrade).

---

## 6. Strengths

1. **Pre-Indexed System Context:** Directly addresses the biggest bottleneck of CLI coding agents—wasted tokens and missed cross-file/cross-repo dependencies.
2. **Agent-Agnostic Integration:** Avoids vendor lock-in by enhancing Claude Code, Codex, Copilot CLI, and Cursor Agent rather than forcing users to abandon existing subscriptions.
3. **Privacy-Conscious Hybrid Model:** Keeps source code local while syncing only structural metadata for the organization graph.
4. **Thoughtful Execution Controls:** `Planned` mode write-isolation and `Coffee` mode's destructive-command guardrails show strong empathy for real engineering risk.

---

## 7. Usability Issues and Friction Points

> **Important Distinction:** Because CodeZero is not yet authenticated/indexed locally, **observed hands-on UI issues** cannot be claimed yet. The subsections below separate **Setup Observations & Pending Hands-On Testing** from **Potential Issues Identified Through Product & Documentation Research**.

### 7.1 Actually Observed During Environment Setup & Testing
- **Extension Installation Verified:** `frigga.code0` **v2.3.0** (`CodeZero AI IDE`) installed cleanly via `code --install-extension frigga.code0` and appears in `code --list-extensions` on VS Code `1.148.0`.
- **Agent CLI Prerequisite Gap Observed Locally:** Running `copilot.exe --version` confirmed the Windows VS Code Copilot shim exists without the underlying Copilot CLI installed, and `claude`, `codex`, and `cursor-agent` are absent from `PATH`.
- **Interactive UI & Indexing Tests (Pending User Sign-In):** Live Frigga Cloud OTP sign-in, organization selection, indexing of `spring-petclinic`, and interactive Chat/Coffee Mode runs are **pending manual user authentication** in VS Code. (See [07_CodeZero_Usage_Reflection.md](./07_CodeZero_Usage_Reflection.md) for the test checklist.)

### 7.2 Potential Issues & Friction Points Identified Through Research & Manifest Analysis
1. **Multi-Step Onboarding & Prerequisite Friction:** Even after installing `frigga.code0`, a first-time user must complete Frigga OTP sign-in + org selection, wait for indexing, and separately install/sign in to an external CLI (`claude`, `codex`, `copilot`, or `cursor-agent`) or configure an OpenRouter key. While v2.3.0 improves visibility by marking undetected agents in the chat header menu (`Locate a CLI...`), Windows users still face binary-type constraints (e.g., `code0.providerPaths` explicitly warns against `claude.cmd` and `copilot.cmd`).
2. **Main-Branch Indexing vs. Local Feature-Branch Drift:** Official FAQs state that CodeZero indexes the `main` branch for the Code Graph while agents read the local working tree. On active feature branches with new classes or refactored methods, the visual Code Graph and Feature Mapping can lag behind local edits.
3. **Blind Spots in Framework/Non-Code Wiring:** In Spring Boot apps like PetClinic, critical links cross non-AST boundaries—e.g., `OwnerController` -> `templates/owners/ownerDetails.html`, `PetValidator` -> `messages/*.properties`, `@Cacheable("vets")` -> `CacheConfiguration`, and `Owner` JPA annotations -> `db/{h2,mysql,postgres}/schema.sql`. Static symbol graphs risk missing these implicit relationships.
4. **No Automated Verification Gate in Coffee Mode:** Coffee Mode executes pre-approved tasks autonomously without step-by-step prompts, yet documentation does not mention automated test/linter gates (`./mvnw test`, Checkstyle, `spring-javaformat:validate`) to halt execution if an early subtask introduces a build or test failure.
5. **Lack of Pre-Edit Blast-Radius Simulation:** While the Code Graph shows connections globally, developers preparing a change (such as modifying `Owner.getPet()` or database column limits) have no visual "blast-radius summary" listing impacted controllers, templates, tests, and AOT hints before approving an edit.
6. **Opaque Context Selection in Chat:** Official troubleshooting notes that if an agent misses cross-repo context, users should check indexing or explicitly mention repo/feature names. Users lack upfront visibility into *what* context slices or token budgets are attached to each prompt.

---

## 8. Opportunities for Improvement

These research-backed friction points directly motivate the 10 prioritized product improvement opportunities detailed in [02_Improvement_Opportunities.md](./02_Improvement_Opportunities.md), led by:
1. **Interactive Blast-Radius & Change Impact Analyzer** *(Recommended Primary PRD)*
2. **Coffee Mode Verification Gates & Auto-Checkpoints**
3. **Framework-Aware Polyglot Edge Resolver (Templates, Configs & Schema Links)**
