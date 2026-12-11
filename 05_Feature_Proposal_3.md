# Feature Proposal 3: Framework-Aware Polyglot Edge Resolver (Templates, Configs & Schema Links)

**Derived From:** Opportunity `OPP-03` ([02_Improvement_Opportunities.md](./02_Improvement_Opportunities.md))  
**Product:** CodeZero (`frigga.code0`) — Frigga Cloud Labs

---

## 1. Feature Title
**Framework-Aware Polyglot Edge Resolver (Templates, Configs & Schema Links)**

---

## 2. Problem Statement
**What CodeZero Already Supports:** CodeZero (`frigga.code0` v2.3.0) uses local Tree-sitter WASM (`@vscode/tree-sitter-wasm`, `web-tree-sitter`) to extract code symbols and imports, and represents cross-service connections in the **Code Graph** as **inferred (dashed) edges** that users can verify.

**The Gap:** Real-world web and enterprise applications rely heavily on **non-AST framework bindings**—HTML templates, configuration keys, annotation strings, internationalization bundles, and SQL DDL schemas—that do not appear as direct language imports. When these polyglot connections are missing from the Code Graph and **Functions / Feature Mapping**, both developers and coding agents get an incomplete picture of how a feature actually works end-to-end.

---

## 3. Target Users
- **Primary:** Full-Stack and Backend Developers maintaining framework-heavy applications (Spring Boot, Django, Next.js, NestJS, Rails).
- **Secondary:** AI Coding Agents (`claude`, `codex`, `copilot`, `cursor-agent`, OpenRouter) relying on CodeZero's graph context to locate all files involved in a feature.

---

## 4. User Pain Points
In **Spring PetClinic** alone, multiple critical relationships cross file-type boundaries without explicit Java imports:
1. **Controller → View Template:** `OwnerController` returns `"owners/ownerDetails"` and `"owners/createOrUpdateOwnerForm"`, which resolve via Thymeleaf conventions to `src/main/resources/templates/owners/*.html`—and those HTML templates bind directly to `owner.pets`, `pet.visits`, and `@{/owners/{id}/pets/new}`.
2. **Entity/Constraint → SQL DDL:** `Pet` and `Owner` length/uniqueness rules mirror `db/{h2,mysql,postgres}/schema.sql` (e.g., `CONSTRAINT unique_owner_pet_name UNIQUE (owner_id, name)` caught by `PetController.isDuplicatePetNameViolation()`).
3. **Annotation/Config → Configuration Bean:** `VetRepository` uses `@Cacheable("vets")`, linking implicitly to `CacheConfiguration.petclinicCacheConfigurationCustomizer()` (`createCache("vets", ...)`), while `Owner.telephone` references `{telephone.invalid}` in `messages*.properties` checked by `I18nPropertiesSyncTest`.
4. **Native Hints:** `PetClinicRuntimeHints` string-references `"db/*"`, `"messages/*"`, and Thymeleaf reflection methods.

If CodeZero misses these links, Feature Mapping stops at the Java controller and AI edits risk breaking templates, i18n keys, or SQL constraints.

---

## 5. Proposed Solution
Build a **Framework-Aware Polyglot Edge Resolver** as an extensible plugin layer inside CodeZero's local Tree-sitter indexer. Instead of indexing only programming-language imports/calls, modular framework resolvers scan templates, `.properties`/`.yaml` configs, SQL DDL files, and framework annotations to emit **Typed Framework Edges** (e.g., `renders-view`, `maps-table`, `uses-cache`, `references-i18n-key`, `exposes-route`) directly into the Code Graph and Feature Mapping views.

---

## 6. Key Functionalities
1. **Typed Framework Edge Schema:** Extends Code Graph edges with clear semantic badges (`renders-view`, `maps-table`, `binds-config`, `uses-i18n-key`, `exposes-http-route`).
2. **Modular Stack Resolvers (Phase 1 Focus):**
   - *Spring Boot / JPA / Thymeleaf Resolver:* Maps `@GetMapping`/`@PostMapping` view returns to `templates/**/*.html`, `@Table(name=...)` to `schema.sql` `CREATE TABLE`, `@Cacheable("x")` to `createCache("x")`, and `{key}` validation messages to `messages*.properties`.
   - *Web/Frontend Config Resolver (parallel track):* Maps Next.js/React API fetches and `.env` / YAML references across frontend and backend repos.
3. **End-to-End Feature Mapping Cards:** Tracing *"Add Pet"* in `Functions` displays the full vertical stack: `createOrUpdatePetForm.html` → `PetController` → `PetValidator` + `PetTypeFormatter` → `OwnerRepository` → `pets` SQL table.
4. **Verify & Pin Controls:** Consistent with CodeZero's existing dashed inferred edges, low-confidence pattern matches appear dashed with one-click **Verify**.

---

## 7. User Workflow
```mermaid
flowchart LR
    A["Add / Re-index Repo in CodeZero"] --> B["Local Indexer Detects Stack (e.g., Spring Boot + Maven)"]
    B --> C["Run Java Tree-sitter + Spring/SQL/Thymeleaf Edge Extractors"]
    C --> D["Store Typed Framework Edges in Local sql.js & Graph"]
    D --> E["Developer Opens Feature Mapping for 'Add Pet'"]
    E --> F["View Complete Path: HTML Form -> Controller -> Validator -> Entity -> SQL Table"]
```

---

## 8. Expected Benefits
- **True Full-Stack Feature Maps:** Eliminates dead-ends where a backend trace stops before HTML views, SQL tables, or config files.
- **Higher First-Turn AI Context Accuracy:** Coding agents automatically receive the matching Thymeleaf template, SQL DDL, and message property file alongside the Java controller.
- **Better Cross-Repo Inference:** Improves CodeZero's existing inferred edges between frontend clients and backend `@GetMapping`/`@PostMapping` routes.

---

## 9. Technical Considerations *(Proposed Design)*
- **Local-First Parsing:** All template, SQL, and `.properties` parsing runs locally inside VS Code using lightweight AST/HTML/SQL grammars (building on `web-tree-sitter` already shipped in `frigga.code0`), keeping source code on-device and syncing only edge metadata.
- **Stack Fingerprinting:** Detect project frameworks automatically from `pom.xml`, `build.gradle`, or `package.json` so irrelevant extractors never waste CPU on indexing.
- **Incremental Re-Indexing:** Re-run only the affected file's extractor on save (e.g., editing `ownerDetails.html` updates only its `renders-view` edges).

---

## 10. Dependencies
- CodeZero local indexing pipeline (`web-tree-sitter` and `sql.js`).
- Code Graph & Feature Mapping UI renderers to display new edge badges and filter toggles (e.g., toggle *Show Templates & SQL*).
- Backend metadata schema update to store typed framework edges for organization-wide graph queries.

---

## 11. Risks and Limitations
- **Framework Diversity:** Supporting every web framework at once is infeasible; must prioritize top ecosystems (Spring Boot/Java, Node/TypeScript/React, Python/Django/FastAPI) via modular adapters.
- **False Positives from String Matching:** Returning a dynamic string variable (`return viewName;`) cannot always be resolved statically; must fall back cleanly to *inferred* dashed edges rather than asserting false certainty.
- **Index Size Growth:** Adding HTML/SQL/config nodes increases graph density; mitigated by hiding non-code nodes behind a quick filter toggle in the global Code Graph while showing them prominently in Feature Mapping.

---

## 12. Success Metrics *(Proposed Targets)*
- **Feature Map Completeness:** `>= 85%` of traced web endpoints in benchmark repos (like Spring PetClinic) resolve both downstream persistence (table/repository) and upstream view/template edges.
- **Cross-Boundary Edit Recall:** `30%` reduction in AI agent follow-up fixes caused by forgotten template, SQL, or `.properties` updates.
- **Indexing Overhead:** `< 15%` increase in local repository indexing time for standard full-stack projects.

---

## 13. Priority and Justification
- **Priority:** **P0 (Strategic Core Capability)**
- **Justification:** CodeZero's competitive moat over generic AI chat tools is *structural understanding*. In modern software—exemplified by Spring PetClinic's reliance on Spring annotations, Thymeleaf views, `application.properties`, and multi-DB SQL scripts—architecture lives across polyglot boundaries, not just inside `.java` imports. Solving polyglot edge resolution makes every other CodeZero feature (Code Graph, Feature Mapping, Chat, and Blast-Radius Analysis) dramatically smarter.
