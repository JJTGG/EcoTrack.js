# Phase 0 baseline audit

**Audit date:** 2026-12-14  
**Scope:** Repository structure, dependencies, deployment automation, current frontend behavior, and integration risks.  
**Method:** Read-only inspection of the default branch and its latest GitHub Actions results. No application source code was changed during this audit.

## Executive result

The Next.js prototype builds and deploys successfully to GitHub Pages. It is not yet an integrated EcoTrack client: the tracking form logs values to the browser console, does not call the backend, does not calculate emissions, and does not persist activity data.

The current frontend is a useful visual and interaction starting point, but its form model does not match the backend calculation domain. The integration work must replace the prototype's free-form/ambiguous inputs with explicit API-compatible activity fields.

## Repository inventory

The default branch is `main`.

- Pages Router: `pages/index.js`, `pages/track.js`, and `pages/_app.js`.
- Shared component: `components/Navigation.js`.
- Styles: global CSS and three CSS Modules.
- Build configuration: `next.config.mjs`.
- Package manifest: `package.json`.
- Automation: `.github/workflows/deploy.yml`.
- Documentation: frontend integration architecture and implementation roadmap.
- No license file is present in the audited tree.

The application uses Next.js static export and GitHub Pages. The configuration derives the repository base path from GitHub Actions environment variables, which is suitable for repository renames provided a fresh Pages deployment succeeds under the new repository name.

## Dependency and build findings

- `package.json` declares Next.js, React, and React DOM.
- Node.js >=20.9.0 is declared; the deployment workflow currently builds with Node.js 22.
- No npm lockfile is present in the tracked repository.
- The workflow runs `npm install`, rather than `npm ci`.
- There is no test script or frontend test framework declared.

**Risk:** dependency resolution is not fully reproducible across builds. Add and commit a lockfile, then use `npm ci` in CI. Introduce automated component/API contract tests before the frontend becomes a critical user interface.

## CI and deployment verification

The latest workflow run for the audited HEAD commit completed successfully on 2026-12-14:

- Node.js setup succeeded.
- GitHub Pages configuration succeeded.
- Dependency installation succeeded.
- Next.js static export/build succeeded.
- Pages artifact upload succeeded.
- Deployment job succeeded.

Earlier runs cancelled during the sequence of documentation commits; the latest run is successful and is the relevant current result.

## Current behavior and integration gaps

The tracking page currently collects:

- Transportation as unrestricted free text.
- Energy as a numeric kWh value, without an energy-source field.
- Diet as Vegetarian, Vegan, or Omnivore.

On submit, the page writes an object to `console.log` and displays a local success message. No network request is made.

The backend calculation library instead expects a supported transport mode plus distance in kilometres, an energy source plus consumption in kWh, and a supported food type plus serving quantity. The frontend's current transportation and diet controls therefore cannot be mapped reliably to the calculation functions. In particular, a single `Omnivore` selection does not identify a food item or quantity.

Other gaps:

- No API client or API base URL configuration.
- No server-side session/authentication integration.
- No durable user-visible activity history.
- No loading, API error, retry, or server-validation states.
- No frontend automated tests.
- The README contains a malformed GitHub Pages URL and should be corrected as part of a later documentation cleanup.

## License and release status

No license file is present. The repository should not be represented as openly licensed until a license is deliberately selected and added after ownership and third-party dependency review. The intended AGPL direction remains a target decision, not a completed license change.

## First implementation milestone

**Milestone 1: Prepare the frontend for a real backend without pretending the prototype already has one.**

1. Add a lockfile and make CI use `npm ci`.
2. Introduce a small typed-by-contract API client layer (JSDoc or a selected TypeScript migration can be decided separately).
3. Replace ambiguous form inputs with explicit activity-specific fields aligned to the backend contract.
4. Add loading, validation, success, and recoverable error states.
5. Add automated tests for form behavior and API request/response handling.
6. Preserve the Pages Router for this milestone; a router migration is not a prerequisite.

**Exit criteria:** deterministic clean install and build; tests cover the capture flow; requests conform to the backend API contract; no success state is shown before the server confirms the write; and no activity data is silently discarded.

## Repository rename note

The intended repository display/name target is `EcoTrack.js` (from `experiment01.js`). The GitHub integration available during this audit supports repository reads and file commits but does not expose the repository-rename operation. The rename has therefore not been performed. Once the repository is renamed in GitHub, the dynamic `basePath` configuration should derive the new Pages path from `GITHUB_REPOSITORY`; verify the new Pages deployment and published URL afterward.

## Audit limitations

This audit inspected the complete tracked file tree on the default branch and the latest CI run. It did not perform a local checkout, local build, browser accessibility audit, dependency vulnerability scan, or production security test.