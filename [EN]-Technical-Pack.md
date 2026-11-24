[EN]

**Project:** `sec-musical-mvp`

**Reference date:** November 4, 2026

**Scope:** software architecture, stack, dependencies, engineering practices, testing, and infrastructure. This report describes the technical foundation; it is not an onboarding guide or a functional specification. It does not detail business rules, individual Firebase rules, indexes, or specific files.

## 1. Executive summary

The Portal Musical is a mobile-first single-page web application built with Vue and Firebase. Its architecture is predominantly client-side and serverless: the frontend communicates directly with Firebase managed services; Cloud Functions are reserved for operations that require privileged execution or server-side processing.

The code uses a pragmatic separation of responsibilities through layers and functional modules. It does not implement formal Clean Architecture or Domain-Driven Design; instead, it applies layering conventions and established patterns where they address concrete needs, without introducing generic abstractions in anticipation of future requirements.

As confirmed by the project owner on November 4, 2026, Specs 01–25 have been built and are in production. Spec 25, covering Web Push notifications, was deployed and validated on desktop and Android on November 3, 2026. Validation on iPhone remains pending, as it requires the PWA to be installed on the iOS home screen.

## 2. Stack and dependencies

### Application and interface

| Technology or dependency | Declared version | Architectural role |
| --- | --- | --- |
| Vue | `^3.5.13` | Reactive interface layer; Single-File Components and Composition API. |
| Vue Router | `^4.5.0` | SPA navigation, guards, and route metadata. |
| Firebase JavaScript SDK | `^13.1.0` | Modular client integration with Authentication, Firestore, Storage, Analytics, and Messaging. |
| Vite | `^6.0.7` | Development server and build tool. |

### Managed backend and runtime

| Technology or dependency | Declared version | Architectural role |
| --- | --- | --- |
| Node.js | `22.23.3` | Runtime for development, Functions, and project Docker images. |
| `firebase-admin` | `14.5.0` | Privileged access to Firebase services from Functions. |
| `firebase-functions` | `7.4.0` | Definition of callable Functions and triggers. |

### Development, quality, and testing

| Technology or dependency | Declared version | Architectural role |
| --- | --- | --- |
| Firebase CLI | `13.29.1` | Emulators, local execution, and project/deployment operations. |
| `@firebase/rules-unit-testing` | `^6.0.0` | Automated authorization tests against the emulators. |
| ESLint | `9.17.0` | Static analysis and enforcement of code conventions. |
| `eslint-plugin-vue` | `9.32.0` | Analysis rules for Vue components and code. |
| Prettier | `3.4.2` | Consistent formatting. |
| `node:test` and `node:assert` | Native to Node.js | Execution and assertions for unit tests without an additional framework. |
| Docker and Docker Compose | — | Isolation and reproducibility of the Firebase Emulator environment and Rules tests. |

Versions with `^` represent declared semver ranges; the lockfile pins the versions actually resolved. Repository manifests are the reference for future version updates.

### Dependencies deliberately not adopted

- **Pinia/Vuex:** there is no external store. Session and shared state are handled with Vue and composables, without introducing another global state layer.
- **Axios or a generic HTTP client:** the main integration uses Firebase SDKs; the project does not maintain its own REST API.
- **UI component library:** the interface uses custom components and tokens to keep the visual foundation small and controlled.
- **Full icon package:** local SVG assets are used, avoiding a large library for occasional needs.
- **Jest/Vitest:** unit tests use Node's native runner. Rules tests use the official Firebase testing library.
- **Express, ORM, or relational database:** there is no traditional server or SQL layer; the operational backend consists of Firebase services and targeted Functions.
- **Browser E2E framework:** none is listed as a dependency in the codebase reviewed; interface validation includes manual navigation and smoke tests.

The small number of dependencies reduces update costs and maintenance surface area. The trade-off is the absence of some ready-made capabilities—such as an E2E suite or third-party UI components—which are not required by the current architecture but should be reconsidered if the scope grows.

## 3. Architecture and layers

In general terms, dependencies flow as follows:

```text
Interface and navigation
        ↓
Composables and use cases
        ↓
Repositories and infrastructure adapters
        ↓
Firebase SDK and managed services

Cloud Functions: specific server-side operations
```

### Layers and responsibilities

- **Presentation:** pages, Vue components, forms, visual states, feedback, and navigation. The interface should not concentrate Firebase queries or serve as the source of authorization.
- **Composables:** reusable state and behavior across components, particularly session and navigation.
- **Application/use cases:** orchestration of workflows, application-level validation, and composition of operations. This keeps the interface decoupled from persistence details.
- **Data access:** repositories encapsulate Firestore queries and writes.
- **File infrastructure:** an adapter centralizes Storage operations. Selection between the emulator and production is centralized rather than spread across screens and use cases.
- **Firebase services:** SDK initialization and environment configuration.
- **Cloud Functions:** an ESM package independent of the frontend. It does not import modules from `src/`; relevant shared contracts are maintained explicitly and verified by tests.

This separation is architectural and convention-based, not imposed by a framework. The goal is to keep dependencies oriented toward the application flow and prevent the visual layer from knowing Firebase implementation details.

## 4. Engineering patterns and concepts

### Patterns identifiable in the codebase

- **Repository pattern:** centralizes data access and reduces queries made directly from screens.
- **Use Case / Application Service:** represents application operations and coordinates the interface, repositories, and infrastructure.
- **Adapter:** isolates file integration with Cloud Storage and standardizes the contract used by the application.
- **Composables:** reuse interface state and logic according to Vue's composition model.
- **Feature-oriented modularity:** organizes functionality by module while keeping reusable components and services outside those modules.
- **Single source of truth:** types, states, capabilities, environment configuration, and cross-cutting parameters are centralized to reduce duplication and inconsistency.
- **Configuration by environment:** a mode selector determines whether emulators or production services are used; domain logic is not split by environment.
- **Defense in depth:** guards and UI controls support the user experience, while effective authorization is enforced in Firebase infrastructure. The interface is not treated as a security boundary.
- **Fail closed / deny by default:** the security posture favors denial by default and explicit grants, tested in the emulators.

These patterns do not mean the project fully adopts Clean Architecture, DDD, CQRS, or microservices. There is no evidence of formal aggregates and bounded contexts, an application command/event bus, or a backend decomposed into independent services. The design is a layered modular architecture suited to the current scope.

### Code practices

- Prefer readable code and explicit structure over comments that compensate for confusing code.
- Maintain cross-cutting rules and values in single sources of truth, avoiding parallel enums, limits, or mappings.
- ESLint enforces mechanical conventions, including braces in conditionals and loops.
- Prettier standardizes formatting; verification commands and commands that modify files are conceptually separate.
- Reuse components when there is a genuine shared pattern; avoid creating generic abstractions without a concrete use.
- Security, contract, and architecture changes undergo human review under the project's technical governance.

## 5. Firebase and infrastructure

Firebase is central to the architecture, not merely a persistence layer:

- **Authentication:** user identity and sessions.
- **Cloud Firestore:** document persistence and application queries.
- **Cloud Storage:** files, accessed through an infrastructure abstraction.
- **Firebase Security Rules:** access enforcement in the managed backend; the UI is defense in depth, not a replacement for Rules.
- **Firebase Hosting:** SPA deployment, fallback routing, caching, and configured security headers.
- **Cloud Functions:** privileged operations and triggers that should not be executed as trusted logic on the client.
- **Firebase Cloud Messaging Web:** push notifications with installation registration and server-side processing.
- **Firebase Emulator Suite:** integrated local environment for Auth, Firestore, Storage, and Functions.
- **GA4 and PWA:** usage analytics, a manifest, and a Service Worker for notifications. The PWA does not implement complete precaching/offline support.

The project uses the same application contract in development and production, switching centrally between emulators and real services. The local environment runs in Docker, with persistence/export of emulator data. Production uses the Blaze plan; Storage and Functions are deployed.

Notification handling combines processing logic separated from Firebase Admin SDK adapters. Limits, failure handling, and retries are in place; exactly-once delivery is not guaranteed. FCM triggers could not be exercised fully in the emulator used, so this flow was validated through production smoke tests.

## 6. Tests and quality evidence

### Testing strategy

- **Unit tests:** `node:test` and `node:assert`, focusing on pure logic, helpers, mappings, notification processing, and Service Worker behavior. Where possible, they run without network access or Firebase dependencies.
- **Rules tests:** `@firebase/rules-unit-testing` against the Firestore and Storage emulators, covering allowed and denied operations with simulated identities.
- **Builds and static analysis:** development/production builds and ESLint form part of the technical regression checks.
- **Manual validation and smoke tests:** complement automated tests for UI flows and resources whose infrastructure is not fully reproduced locally.

The most recent regression record consulted, dated November 3, 2026, reports **208 passing unit tests** and **162 passing Rules tests**, as well as passing ESLint and builds. These numbers represent test cases, not a coverage percentage.

### Limits of demonstrated coverage

- No percentage coverage report for lines or branches is configured.
- No automated browser E2E framework was identified among the dependencies reviewed.
- FCM trigger validation relies on production smoke tests due to the documented emulator limitation.
- Web Push was validated on desktop and Android; iPhone validation remains pending.

These limits are stated explicitly to avoid turning passing existing tests into unsubstantiated claims of complete coverage.

## 7. Development methodology and governance

Development is **spec-driven** and **documentation-first**. Specs describe scope, technical decisions, acceptance criteria, and validation; Steering documents establish permanent architecture, UX, security, and process guardrails.

Execution is incremental, in small, reviewable batches. Changes must remain within the active spec's scope; structural decisions, new dependencies, contracts, and security require human validation. Status documentation is updated alongside implementations to reduce divergence between code, decisions, and production.

Kiro is used as an implementation accelerator, not as an autonomous authority over architecture or product. Before changing code, the process requires identifying the relevant spec and sources, checking what already exists, proposing the simplest solution, and validating the result. Graphify/Repomix maps are navigation and context resources; they do not replace the code or the project's decision sources.

There is local automation through scripts and Docker, but the material reviewed does not establish the existence of an external CI runner. Therefore, this report does not claim that a CI pipeline is configured.

## 8. Recorded technical constraints and points of attention

- **Runtime compatibility:** an `engines` warning was recorded: `@firebase/app` 0.16.x declares Node `>=24.12`, while the adopted and validated runtime is Node `22.23.3`. The documented decision was to keep Node 22 at that time, without an override or immediate migration.
- **Dependency audit:** the audit recorded on October 30, 2026, identified four high-severity findings in the transitive dependency `@grpc/grpc-js` 1.9.16 in the frontend dependency tree. The record notes that the affected Node code is not included in the browser bundle; the Functions dependency tree showed no vulnerabilities in that audit. The audit was not repeated for this review, so these figures are a dated record, not an up-to-date vulnerability assessment.
- **FCM delivery:** there is no durable deduplication guaranteeing exactly one delivery per event; the client reduces duplicates through a presentation mechanism. This is a reliability characteristic, not a guarantee of single delivery.

## 9. Documentation sources

This report was consolidated from dependency manifests, contribution and architecture documentation, setup and testing guides, Specs 01–25, Steering documents, execution records, and project relationship maps. After future changes, versions and deployment status should be checked against the manifests and the living execution record; detailed functional rules remain in their respective Specs and are outside the scope of this report.