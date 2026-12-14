# EcoTrack frontend architecture and backend integration

**Status:** Target architecture  
**Repository:** JJTGG/experiment01.js  
**Framework:** Existing Next.js and React application

## 1. Responsibility

The web application is the presentation and interaction layer for EcoTrack. It must not become a second calculation engine.

The frontend owns registration, sign-in, account settings, activity entry, activity history, report presentation, and accessible responsive interactions.

The backend owns authentication and authorization decisions, canonical validation and normalization, activity persistence, factor selection, emissions calculations and provenance, reports, and exports.

## 2. Integration topology

Preferred production topology:

**Browser -> Next.js application -> same-origin /api proxy -> EcoTrack API -> PostgreSQL**

The browser communicates with the API through the same HTTPS origin. A reverse proxy routes /api/v1 to the Python backend.

Do not store session identifiers, access tokens, or refresh tokens in localStorage or sessionStorage. Use secure, HttpOnly cookies managed by the backend. State-changing cookie-authenticated requests must include CSRF protection.

If hosting forces separate frontend and API origins, document the exact allowed origins and test CORS, cookie, SameSite, and CSRF behavior. Do not use wildcard credentialed CORS.

## 3. Frontend application areas

- Public landing and methodology information.
- Registration and sign-in.
- Authenticated dashboard.
- Activity creation and editing.
- Activity history and detail.
- Reports and trends.
- Profile, regional preferences, export, and account deletion.

The existing Pages Router may remain for the first integration. A router migration is not required merely to implement the product.

## 4. API client

Create one centralized API client/service layer. UI components should not construct arbitrary API URLs or duplicate request/error handling.

The client must:
- Use request and response shapes aligned with the backend contract.
- Include credentials for same-origin session cookies where required.
- Attach CSRF tokens to protected mutations.
- Normalize API errors for consistent user feedback.
- Handle expired sessions and unauthorized responses.
- Support aborting obsolete requests.
- Avoid logging personal activity inputs or authentication data.
- Never calculate authoritative emissions in the browser.

The backend OpenAPI document is the contract source. Generated client types may be introduced after the API schema stabilizes.

## 5. User experience requirements

- All form controls have programmatic labels.
- Validation errors identify the affected field and explain how to correct it.
- Loading, empty, success, and failure states are explicit.
- Destructive actions require clear confirmation.
- Keyboard navigation and visible focus states work throughout.
- Layouts remain usable on narrow mobile screens.
- Color is not the sole way to communicate status.
- Reports show units, date range, timezone, and estimate limitations.
- Unsupported factor coverage is shown as unavailable, not as zero emissions.

## 6. Data handling

- Do not cache private activity responses in shared caches.
- Avoid persisting personal activity inputs in browser storage.
- Clear in-memory user data when signing out.
- Prevent stale account data from appearing after account switching.
- Treat export downloads as sensitive and do not expose public URLs.
- Do not send personal activity details to third-party analytics by default.

## 7. Static export and deployment change

The current project uses Next.js static export and GitHub Pages. The selected application design requires server-mediated session handling and a normal Next.js runtime.

Therefore:
- Remove static export only as part of the deployment migration, not as an isolated change that breaks the current site.
- Retire GitHub Pages as the production target once the replacement deployment works.
- Keep GitHub Actions for build/test/deploy automation where useful.
- Configure frontend and API behind one HTTPS origin where feasible.
- Keep secrets exclusively in deployment environment configuration.

The production hosting provider remains unselected until cost and operational requirements are validated.

## 8. Accessibility and quality

Target WCAG 2.2 AA.

Add automated checks for form validation and submission, authentication and session expiry, API error/loading states, activity create/edit/delete, report filters and date boundaries, keyboard navigation, accessible names, and responsive behavior.

A successful production build alone is not sufficient release verification.

## 9. Current prototype gaps

The existing README describes submissions as console output and explicitly states that the app does not calculate emissions, persist records, or connect to a database. The form fields also do not yet match the backend's structured activity inputs.

The first integration work must replace those prototype assumptions with the backend contract. Do not preserve free-text fields or broad diet labels if they cannot map to a validated activity schema.