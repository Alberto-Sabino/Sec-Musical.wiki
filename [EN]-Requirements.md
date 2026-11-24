[EN]

**Project:** `sec-musical-mvp` · **Version:** 1.0 · **Consolidated:** November 4, 2026

**Status:** All features described below have been delivered and are in production.

> Consolidated catalog of the product's functional requirements (FRs) and non-functional requirements (NFRs). It describes the current final behavior; intermediate decisions that were later replaced are not treated as current features. The status reported by the project owner takes precedence over conflicting historical snapshots.

## 1. Purpose and actors

The Portal centralizes official documents and organizes requests between music coordinators and secretaries. Its product modules are **Library** and **Requests**, complemented by authentication, profile management, navigation, auditing, analytics, and notifications.

- **User/Coordinator:** views available documents, creates requests, and tracks their own requests.
- **Administrator/Secretary:** manages files and handles requests according to their permissions and sectors. They may have access to more than one sector but work with one active sector at a time.
- Actions are controlled by **capabilities**. `cargo` identifies/displays the user's role but does not grant authorization by itself.

## 2. Functional requirements

### FR-01 — Authentication, session, and context

- Email and password login, and sign-out.
- Load the operational document/context after authentication: account status, capabilities, and associated sectors.
- Handle session loading, valid sessions, inactive users, invalid context, authentication failures, and expired sessions distinctly, with feedback and predictable navigation.
- Use guards to restrict protected routes and routes incompatible with the user's permissions.
- Provide an active-sector selector for administrators with access to more than one sector; administrative operations respect the selected sector.
- Require a password change on first access: redirect the user to the password-change flow and block operational access until it is completed.

### FR-02 — Password and account

- Provide a public **Forgot password** flow initiated from the login screen, with a password-reset email.
- The reset link returns to the application; the code is validated and allows the user to set a new password.
- An authenticated user can change their own password after reauthentication.
- The **My Information** screen displays profile details and relevant context and provides actions to change the password and sign out.
- Recovery messages do not confirm whether a particular email address is registered; errors do not expose internal details, and passwords are never displayed in plain text.

### FR-03 — Home and navigation

- The authenticated home screen displays the user's context, the active sector when applicable, and access to the Library and Requests modules.
- A persistent bottom navigation bar in the authenticated area, absent from the login screen, enables direct navigation between modules and highlights the active module. The bar is for navigation, not creation actions.
- Navigating between modules does not require returning to Home.
- `← Back` appears on internal screens and uses the actual navigation history.
- When leaving a form with unsaved changes, the system asks for confirmation; it does not block navigation when there are no pending changes.
- Provide access to the profile through an account action/icon in the authenticated area.

### FR-04 — Library: browsing and downloading

- List and discover files by type/category, with an icon representing each type.
- Search by name and display results and file details with relevant metadata.
- Provide authenticated downloads of Library-supported formats, including PDF and XLSX.
- Support legacy files without extension metadata by inferring the extension from the filename when applicable.
- Visually identify global and private files; access depends on visibility, sector, and the user's permissions.
- Loading, error, and empty-result states preserve context and provide clear feedback.

### FR-05 — Library: administration

- An authorized user can add a file with metadata, edit its data, replace the binary file, and remove it.
- The removal confirmation identifies the affected file.
- A file's scope can be global or restricted to a sector; only users with the corresponding permission can administer files within that scope.
- Uploads validate the permitted format, extension, MIME type, size, and structure/category; validation does not rely solely on the browser.
- File operations use real Cloud Storage in production and the Storage Emulator in development, preserving the same contract.
- Relevant administrative operations generate basic audit records.

### FR-06 — Requests: user/coordinator

- Create a request with the type, fields, and sector context defined by the product.
- List the user's own requests, open their details, and view status, dates, information, and history.
- Edit or cancel a request while it is open.
- View the response and download the final file when the request is completed and the file is available.
- The current flow does not allow a user to attach a file when creating a request.
- After a successful download of the final attachment, record the view for auditing.

### FR-07 — Requests: administrator/secretary

- Provide a request queue for the active sector, with access to details and history.
- Take ownership of an open request through a transactional operation; record the person responsible and prevent concurrent assignment.
- The assigned person performs the administrative actions defined by the workflow.
- Record public comments visible to the requester; there is no separate internal-comment channel.
- Attach a final PDF response of up to 2 MB; complete or cancel the request according to valid transitions.
- Record relevant actions and changes in the history/audit log. An attachment view is recorded only after the requester completes the download.
- The workflow allows a single final attachment per request.

### FR-08 — Request lists

- User and administrator lists provide always-visible filters by status and type.
- Status supports multiple selections and initially has **Open** and **In Progress** selected; type is an optional single selection.
- Apply the selected filters together and sort requests from newest to oldest.
- Paginate the filtered list in groups of 15 items; pagination appears only when there are more than 15 results, shows total items/pages, and provides next, previous, and page-number navigation.
- Changing a filter returns the user to the first page; pagination does not point to a nonexistent page.
- The empty state displays an SVG illustration and clear text without removing filters or context.
- The request type is identifiable by an icon in lists and details.

### FR-09 — Final access and visibility model

- Permissions are expressed as capabilities for reading/managing the Library, creating/viewing/acting on Requests, and authorized actions on users.
- Firestore uses the user's capabilities; Storage uses synchronized claims. A missing capability does not grant access.
- Library files distinguish public/private visibility and global/sector scope.
- The final model uses `arquivo_privado` and capabilities/claims. The intermediate mechanisms `nivel_acesso` and `admin_global` were removed; they are not current requirements or rules.
- The project has an authorized server-side mechanism to synchronize claims derived from the user's record.

### FR-10 — Web Push notifications

- Users can enable push notifications, subject to browser permission.
- Register and maintain Firebase Installation IDs (FIDs) associated with the account, including their lifecycle and revocation/unregistration.
- Cloud Functions send server-side notifications to eligible active administrators when relevant request creation/update events occur.
- Handle messages in the foreground and background and allow interaction to open the corresponding request.
- Handle invalid FIDs, failures, and retries; client-side tags reduce visual duplication without guaranteeing exactly-once delivery.

**Compatibility:** Spec 25 has been deployed and validated on desktop and Android. On iPhone, Web Push requires the PWA to be installed on the home screen. It has also been successfully validated on iOS through the PWA flow.

### FR-11 — Auditing, analytics, and deployment

- Record audit events relevant to Library administration, the request lifecycle, and viewing the final attachment.
- Instrument usage with Google Analytics 4, including screen views and navigation and module interactions, according to the project's event plan.
- Deploy the SPA to Firebase Hosting, integrated with production Authentication, Firestore, Storage, and Functions.
- Provide a development environment with Firebase emulators; local/production mode selection is centralized and does not require separate screens or contracts.

## 3. Non-functional requirements

### NFR-01 — Security and privacy

- Deny access by default and enforce authorization in Firebase services; guards and visual controls are complementary, not a security boundary.
- Restrict data and files by identity, active status, capability, sector, and visibility.
- Validate data and uploads at the infrastructure layer; protect operations against changes to fields, paths, or states outside the contract.
- Protect credentials and personal data; do not expose passwords or internal details in error responses.
- Do not treat the displayed role as a permission or a public URL as an access control.

### NFR-02 — Integrity and traceability

- Keep data contracts and paths consistent between the emulator and production.
- Use transactions for critical concurrent operations and block invalid transitions.
- Record authorship and references in audit events; protect records from unauthorized client-side changes.
- Synchronize claims with user records and remove invalid FCM identifiers.

### NFR-03 — Usability, responsiveness, and accessibility

- Use a mobile-first approach that is responsive and readable on small screens.
- Provide straightforward forms, concise text, predictable primary actions, and consistent visual states.
- Distinguish destructive actions and identify the affected object in confirmations.
- Use visible focus, accessible modals, and cues beyond color to communicate states.
- Respect reduced-motion preferences; animations should be subtle and should not interrupt tasks.

### NFR-04 — Performance and visual stability

- Keep dependencies and the interface lean, avoiding large libraries when unnecessary.
- Use motion without visual instability or unnecessary layout shifts.
- Display loading states without showing misleading empty content while data is being fetched.
- Configure caching to balance versioned assets with updates to HTML and the Service Worker.

### NFR-05 — Compatibility and availability

- Operate as an SPA in desktop browsers and on mobile devices compatible with the services used.
- Require the PWA to be installed on the home screen for Web Push on iOS.
- The PWA does not provide a complete offline mode or general precaching.
- File operations are real in both modes: the local Storage Emulator and Cloud Storage in production.

### NFR-06 — Quality and testability

- Test pure logic with unit tests and authorization with allowed and denied scenarios in the emulators.
- Run Rules tests in a reproducible Docker environment, alongside builds and static analysis.
- Regression results recorded on November 3, 2026: 208 unit tests and 162 Rules tests passed; ESLint and builds passed.
- These numbers are test cases, not a coverage percentage. There is no reported percentage of line/branch coverage or declared browser E2E suite.

### NFR-07 — Maintainability and controlled evolution

- Separate the interface, use cases, repositories, and infrastructure; centralize shared contracts.
- Document decisions and update the project status alongside implementations.
- Develop in reviewable batches/specs without unapproved scope expansion; security and contract changes require human review.
- Use graph maps to navigate context, not as a substitute for code or decision sources.

## 4. Traceability of Specs 00–25

| Spec | Delivery consolidated in the catalog |
| --- | --- |
| **00 — Kit structure** | Map of the repository structure and context blocks; a foundation for navigating documentation, with no standalone screen functionality. |
| **01 — Technical foundation** | Vue/Firebase application, environments, structure, emulators, and version-controlled security foundation. |
| **02 — Authentication and context** | Login, logout, session, user context, active sector, and guards. |
| **03 — Design system** | Tokens, reusable components, mobile-first layout, and common visual states. |
| **04 — Library: browsing** | Browsing, initial filters, details, and authenticated downloads. |
| **05 — Library: administration** | File creation, editing, replacement, removal, and basic auditing. |
| **06 — User requests** | Creation, viewing, editing/cancellation while open, and response download. |
| **07 — Administrative requests** | Queue, transactional assignment, public comments, final attachment, and completion/cancellation. |
| **08 — Security and critical tests** | Data/file protection, auditing, valid transitions, and authorization tests. |
| **09 — Sprint 1 execution** | Operational delivery of the foundation, authentication, design system, and end-to-end Library. |
| **10 — Sprint 2 execution** | End-to-end Requests delivery, security validation, and pilot deployment. |
| **11 — Local infrastructure** | Central selection between emulator and production; real Storage via SDK in both modes; mock removal. |
| **12 — Types and registration** | Type adjustments and inclusion/use of `comum_congregacao` in the defined context and data. |
| **13 — Shell and navigation** | Home, context, sector selector, bottom bar, active module, back navigation, and form protection. |
| **14 — Library: discovery** | Search by name, navigation by type, metadata, legacy compatibility, and centrally validated uploads. |
| **15 — Requests: lists** | Filters, sorting, pagination, icon-based identification, linear details, and empty state. |
| **16 — Password and profile** | Password recovery/reset/change and account data and actions consolidated in My Information. |
| **17 — Claims and hardening** | Authorized claims synchronization and strengthened Firestore/Storage authorization. |
| **18 — Global Library** | Global/sector scope and corresponding governance, consolidated in the final capability-based model. |
| **19 — UI Motion** | Lightweight, consistent animations with attention to visual stability and reduced motion. |
| **20 — First access** | Mandatory password change before operational access when marked as pending. |
| **21 — Attachment auditing** | Attachment-viewed event only after a successful download by the requester. |
| **22 — Capabilities and claims** | Capability-based permission model and claims mirrored to Storage. |
| **23 — Authorization hard cut** | Removal of legacy mechanisms; final capabilities/claims model, informational `cargo`, and `arquivo_privado`. |
| **24 — Storage hardening** | Additional path/extension/level validations, anti-bypass tests, and seed consistency. |
| **25 — FCM Web** | FID registration and server-side notifications for Request events in the foreground and background. |

## 5. Explicit boundaries of the delivered scope

To avoid interpreting historical items or future ideas as current features, the MVP does not include: a complete user-management interface; multiple attachments per request; internal comments separate from public comments; an advanced approval workflow; automatic form generation; a traditional backend; or a complete offline experience.

## 6. Consolidation references

Content consolidated from the repository context kit, Specs 01–25, Steering documentation, the master technical document, module documentation, tests, and execution records. The traceability table above groups Specs by delivery and avoids duplicating functionality when a later spec improves or replaces its implementation.