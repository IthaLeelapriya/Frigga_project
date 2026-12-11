# Phase 5: CodeZero Usage Reflection (Hands-On Testing Template)

**Product Tested:** CodeZero (`frigga.code0` **v2.3.0**, installed & verified in VS Code `1.148.0`)  
**Target Repository:** `spring-projects/spring-petclinic` (`c:\Users\HP\OneDrive\Desktop\Frigga\spring-petclinic`)  
**Status:** **PENDING USER AUTHENTICATION & HANDS-ON EXECUTION**  
*(The `frigga.code0` v2.3.0 extension is installed and verified, and `spring-petclinic` is cloned locally. Live UI tests require interactive Frigga Cloud OTP sign-in, organization selection, repository indexing, and either an OpenRouter key or a signed-in agent CLI such as `claude`, `codex`, `copilot`, or `cursor-agent`.)*

> **Quick Checklist Before Filling In:**
> 1. Run `code "c:\Users\HP\OneDrive\Desktop\Frigga\spring-petclinic"` in your terminal to open Spring PetClinic in VS Code.
> 2. Click the **CodeZero** icon in the Activity Bar and complete **Frigga Sign-In (OTP + Organization)**.
> 3. Add and index `spring-petclinic` (`Code Zero: Add a Repository to Your Team's Graph` / `+` button).
> 4. *(For Chat/Agent prompts)* Either connect **OpenRouter** (`CodeZero: Connect OpenRouter` — free models supported) or install/authenticate `claude` / `copilot` / `codex` / `cursor-agent`.
> 5. Execute the 5 scenarios below and replace the `[FILL IN: ...]` placeholders with real observations and screenshots.

> **Integrity Note:** Per assignment guidelines, no CodeZero outputs, screenshots, or verification results have been fabricated. Below are 5 structured test scenarios pre-designed for `spring-petclinic` with pre-verified source-code baselines so each category can be recorded accurately once live sign-in is complete.

---

## Usage Example 1: Understanding the Overall Codebase

- **Category:** 1. Understanding the overall codebase
- **Objective:** Evaluate how quickly CodeZero helps a new developer grasp the overall architecture, package organization, and build/database stack of Spring PetClinic without manually reading every file.
- **Prompt or Action Performed:**
  - *UI Action:* Open `spring-petclinic` in VS Code → Open CodeZero Sidebar → Add & index repository → Inspect **Code Graph** top-level view.
  - *Chat Prompt (if agent connected):* `"Give me an architectural overview of spring-petclinic: main packages, how controllers access data, supported databases, and how tests are structured."`
- **What CodeZero Returned:**
  - `[FILL IN: Describe what the Code Graph showed and/or paste key summary points returned by CodeZero Chat. Attach screenshot reference if captured.]`
- **What I Learned:**
  - `[FILL IN: Note what became clear immediately vs. what required follow-up prompts.]`
- **What I Independently Verified in the Source Code:**
  - *Pre-verified baseline from local repo:* `PetClinicApplication.java` boots a Spring Boot `4.2.0` app with Java 17; code is organized into `model`, `owner`, `vet`, and `system` vertical slices; controllers inject repositories (`OwnerRepository`, `PetTypeRepository`, `VetRepository`) directly with **no Service classes** in `src/main/java`; `application.properties` defaults to H2 (`db/h2/schema.sql`) while supporting MySQL and PostgreSQL.
  - `[FILL IN: Confirm whether CodeZero accurately identified the absence of a service layer and all 4 packages.]`
- **Observation or Limitation:**
  - `[FILL IN: Record latency, indexing behavior, any missed non-Java files like pom.xml/docker-compose.yml, or UX friction.]`

---

## Usage Example 2: Identifying Relationships Between Modules

- **Category:** 2. Identifying relationships between modules
- **Objective:** Test whether CodeZero accurately maps cross-package and entity-to-database relationships between `model`, `owner`, `vet`, and `system`.
- **Prompt or Action Performed:**
  - *UI Action:* Expand `model` and `owner` nodes in **Code Graph**; inspect direct vs. inferred (dashed) edges between `Person`, `Owner`, `Pet`, `Visit`, `OwnerController`, and `PetController`.
  - *Chat Prompt (if agent connected):* `"Show all relationships between BaseEntity, Person, Owner, Pet, Visit, PetType, and their controllers/repositories."`
- **What CodeZero Returned:**
  - `[FILL IN: Describe edges displayed in Code Graph (direct vs. dashed/inferred) and Chat output.]`
- **What I Learned:**
  - `[FILL IN: Note how clearly inheritance (@MappedSuperclass) vs. JPA associations (@OneToMany, @ManyToOne) appeared.]`
- **What I Independently Verified in the Source Code:**
  - *Pre-verified baseline from local repo:* `Owner` extends `Person` (`model`), `Pet` and `PetType` and `Specialty` extend `NamedEntity` (`model`), `Visit` extends `BaseEntity` (`model`). `Owner` has `@OneToMany` to `Pet`; `Pet` has `@ManyToOne` to `PetType` and `@OneToMany` to `Visit`. Both `PetController` and `VisitController` depend on `OwnerRepository` rather than separate `PetRepository`/`VisitRepository` interfaces.
  - `[FILL IN: Record whether CodeZero caught that Pet/Visit have no dedicated JPA repositories and instead persist through OwnerRepository cascade.]`
- **Observation or Limitation:**
  - `[FILL IN: Note whether Thymeleaf templates or schema.sql foreign keys appeared in the graph or were omitted.]`

---

## Usage Example 3: Tracing a Particular Application Feature

- **Category:** 3. Tracing a particular application feature
- **Objective:** Evaluate CodeZero's **Feature Mapping** capability on a real end-to-end user workflow: **Registering/Adding a New Pet for an Owner**.
- **Prompt or Action Performed:**
  - *UI Action:* Open **Feature Mapping** in CodeZero → Trace feature `"Add / Edit Pet"` (or `PetController.processCreationForm`).
  - *Chat Prompt (if agent connected):* `"Trace the full execution flow when a user submits the 'Add Pet' form at POST /owners/{ownerId}/pets/new, including validation, duplicate checks, and view rendering."`
- **What CodeZero Returned:**
  - `[FILL IN: List the files, methods, and execution steps surfaced by Feature Mapping / Chat.]`
- **What I Learned:**
  - `[FILL IN: Note how helpful Feature Mapping was compared to manually clicking Go-To-Definition in VS Code.]`
- **What I Independently Verified in the Source Code:**
  - *Pre-verified baseline from local repo:* `PetController` (`@RequestMapping("/owners/{ownerId}")`) binds `PetValidator` via `@InitBinder("pet")` and populates `types` via `PetTypeRepository.findPetTypes()` + `PetTypeFormatter`. `processCreationForm` validates non-duplicate pet names (`owner.getPet(pet.getName(), true)`), rejects future `birthDate`, calls `owners.saveAndFlush(owner)`, catches `DataIntegrityViolationException` (`unique_owner_pet_name`), and redirects to `/owners/{ownerId}` using view `pets/createOrUpdatePetForm.html`.
  - `[FILL IN: Verify whether CodeZero included PetValidator, PetTypeFormatter, schema.sql unique constraint, and createOrUpdatePetForm.html.]`
- **Observation or Limitation:**
  - `[FILL IN: Record any missing links (e.g., HTML form template or DB constraint) or confusing labels in Feature Mapping.]`

---

## Usage Example 4: Understanding Dependencies

- **Category:** 4. Understanding dependencies
- **Objective:** Test how well CodeZero surfaces build, caching, validation, and runtime dependencies—especially cross-cutting dependencies like JCache/Caffeine, Checkstyle/Spring JavaFormat, and GraalVM runtime hints.
- **Prompt or Action Performed:**
  - *UI Action:* Inspect `system` and `vet` nodes in **Code Graph** (`CacheConfiguration`, `VetRepository`, `PetClinicRuntimeHints`) and review `pom.xml` / `build.gradle`.
  - *Chat Prompt (if agent connected):* `"What caching, validation, database, and build-quality dependencies does spring-petclinic rely on, and where are they configured in code?"`
- **What CodeZero Returned:**
  - `[FILL IN: Summarize dependency relationships identified by CodeZero.]`
- **What I Learned:**
  - `[FILL IN: Note any unexpected dependencies or config links surfaced.]`
- **What I Independently Verified in the Source Code:**
  - *Pre-verified baseline from local repo:* `pom.xml` includes `spring-boot-starter-cache`, `javax.cache:cache-api`, `caffeine`, `h2`/`mysql-connector-j`/`postgresql`, `spring-javaformat-maven-plugin`, `nohttp-checkstyle`, `cyclonedx-maven-plugin`, and `testcontainers`. `VetRepository` uses `@Cacheable("vets")`, configured programmatically in `CacheConfiguration.java`. `PetClinicRuntimeHints.java` explicitly registers reflection/resource hints for `db/*`, `messages/*`, `BaseEntity`, `Person`, `Vet`, and Thymeleaf utilities.
  - `[FILL IN: Verify if CodeZero connected VetRepository's @Cacheable("vets") to CacheConfiguration and pom.xml dependencies.]`
- **Observation or Limitation:**
  - `[FILL IN: Note how CodeZero handles Maven/Gradle dependency metadata or annotation-driven dependencies.]`

---

## Usage Example 5: Exploring Git History and Development Workflows

- **Category:** 5. Exploring Git history and development workflows
- **Objective:** Evaluate CodeZero's **Git Workspace (Git Tree)**, commit visualization, and inline file blame while inspecting recent bug fixes and CI/build workflows in `spring-petclinic`.
- **Prompt or Action Performed:**
  - *UI Action:* Open **Git Tree** in CodeZero sidebar → Inspect recent commit history (`1a87d29`, `8b9d463`, `1fc12f5`, `500158f`, `f3c7483`, `88e37c1`) → Open `PetController.java` or `OwnerController.java` and inspect inline blame / diff view.
  - *Chat Prompt (if agent connected):* `"Summarize the last 10 commits in spring-petclinic and explain what validation or database bugs were recently fixed."`
- **What CodeZero Returned:**
  - `[FILL IN: Describe Git Tree UI behavior, diff/blame readability, and commit summary output.]`
- **What I Learned:**
  - `[FILL IN: Compare using CodeZero's Git Tree vs. VS Code's built-in Source Control / git CLI.]`
- **What I Independently Verified in the Source Code:**
  - *Pre-verified baseline from local repo:* Recent `git log` confirms `1fc12f5` upgraded Spring Boot to `4.2.0`; `500158f` added out-of-bounds pagination redirects in `OwnerController`; `f3c7483` validated `Visit.description` length; `3c7ab98` prevented HTTP 500 on long `Owner` city/address inputs; `88e37c1` fixed PostgreSQL `unique_owner_pet_name` migration issues; CI uses `.github/workflows/maven-build.yml`, `gradle-build.yml`, and `deploy-and-test-cluster.yml`.
  - `[FILL IN: Confirm accuracy of CodeZero's Git history/blame views on these commits.]`
- **Observation or Limitation:**
  - `[FILL IN: Note any UI lag, missing PR context, or improvements vs. native VS Code Git.]`
