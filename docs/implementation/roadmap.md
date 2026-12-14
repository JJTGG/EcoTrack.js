# EcoTrack frontend implementation roadmap

**Status:** Planned work breakdown  
**Scope:** JJTGG/experiment01.js

## Phase 0 — Baseline

1. Inspect the complete tracked file tree and current default branch.
2. Run the existing production build and record the actual result.
3. Inspect pages, components, styles, workflow configuration, and dependency lockfiles.
4. Verify the current Next.js version and static-export behavior.
5. Review accessibility and responsive behavior.
6. Add a frontend test strategy and CI checks.

**Exit:** Known build state, file inventory, dependency status, and documented prototype limitations.

## Phase 1 — Frontend foundations

1. Define route and page boundaries.
2. Establish shared layout, navigation, form, feedback, and loading components.
3. Establish centralized environment configuration.
4. Add one API client/service layer.
5. Establish error handling and session-state behavior.
6. Add linting, formatting, and frontend test tooling based on the inspected repository.

**Exit:** Maintainable client foundation with no duplicated API logic.

## Phase 2 — Authentication

1. Build registration and sign-in pages.
2. Implement verification and password recovery flows.
3. Add authenticated route handling.
4. Handle expired/revoked sessions.
5. Add sign-out and clear private in-memory data.
6. Test CSRF and cookie behavior against the backend deployment topology.

**Exit:** Users can securely enter and leave their accounts.

## Phase 3 — Activity workflows

1. Replace console-only form submission with API requests.
2. Align inputs with backend canonical activity schemas.
3. Add field-level validation and accessible feedback.
4. Implement activity history, detail, edit, and delete.
5. Display calculation status and factor provenance.
6. Show unsupported coverage honestly.

**Exit:** Authenticated users can manage their own supported activity records.

## Phase 4 — Dashboard, reports, and account controls

1. Implement daily, weekly, monthly, and custom-range views.
2. Add category breakdowns and trends.
3. Display units, timezone, date ranges, and limitations.
4. Add regional preferences.
5. Add data export and account deletion interfaces.

**Exit:** First individual user journeys are complete.

## Phase 5 — Deployment and release hardening

1. Replace static-export deployment with a server-capable Next.js runtime.
2. Configure same-origin API routing where possible.
3. Add production environment configuration without committing secrets.
4. Add automated browser/component tests.
5. Run accessibility and responsive checks.
6. Verify no private data leaks into shared caches or third-party analytics.
7. Publish setup and deployment documentation.

**Exit:** Frontend is ready for a controlled public beta alongside the backend.

## Implementation dependency

Do not build activity forms against guessed request shapes. Wait for backend input schemas and the OpenAPI contract to be implemented and reviewed, then generate or verify frontend request/response types against that contract.