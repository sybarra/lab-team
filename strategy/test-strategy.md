# Conduit test strategy

Status: draft. The QA suite, Docker files and CI pipeline described here are planned and do not exist yet.

## Scope
Purpose: define what is tested.

- In: REST API under `/api` (users, user, profiles, articles, feed, favorites, comments, tags) and the React UI (home, register, login, settings, editor, article and comments, profile and favorites, not found).
- In: persisted data in Postgres, checked where an API response alone is not enough.
- Out for now: MySQL, load and security scanning, AWS, and the LLM feature (not built; its evaluation suite is planned).
- Existing: a few Vitest unit tests for helpers in `conduit-app` (not run as part of this draft). Dev does not edit QA tests; QA does not fix app code.

## Risks
Purpose: decide where to test first.

| Risk | Basis | Priority |
|---|---|---|
| Valid requests return 500 (article without `tagList`, user update without password) | Known defects | P1 |
| Authentication and ownership: acting without a token or on another user's content | Core behavior | P1 |
| API differs from the RealWorld spec (all 13 official Hurl files fail; delete returns 200, not 204) | Known | P2 |
| Schema built by `sync({ alter: true })` at startup, so a fresh database can differ from a used one | Known setup issue | P2 |
| Pagination, filters, slugs and tags return wrong data | Core behavior | P2 |
| UI has accessibility barriers | Not yet assessed | P3 |

## Layers
Purpose: put each check at the cheapest level that can catch the failure. All QA layers are planned.

| Layer | Tool | Covers |
|---|---|---|
| API | Playwright, TypeScript | Most coverage: status codes, bodies, auth, validation, ownership, DB checks |
| UI | Playwright, TypeScript | Few key journeys: register, log in, publish, edit, delete, comment, favorite, follow |
| Contract | RealWorld Hurl specs as the reference; contract tooling later (stretch) | Response shapes and status codes |
| Accessibility | axe with Playwright | Main pages, logged out and logged in |
| Performance | k6, later (stretch) | Not in current scope |

## Data approach
Purpose: keep tests independent and repeatable.

- Each test creates what it needs through the API, using data builders with unique usernames, emails and titles.
- No reliance on seeders or on test order. Synthetic data only; no real personal data or committed secrets.
- Disposable Postgres: a throwaway container now, a Compose stack (planned) later. Start the app once before any seeding.
- DB checks are read-only.

## Entry and exit criteria
Purpose: say when testing can start and when it is enough.

Entry:
- App builds and starts against a fresh Postgres, and the API answers.
- The change has an issue with expected behavior.

Exit:
- Planned tests for the change have run, and all P1 tests pass.
- No open P1 defect for the change; every other failure has a linked issue.
- Known-defect tests are marked as expected failures with the issue link, not deleted or skipped silently.
- Results recorded in `results/YYYY-MM-DD-<suite>.md`.

## Automated vs not
Purpose: spend automation effort where it repays.

- Automate (planned): API regression, key UI journeys, axe checks, spec conformance, a smoke subset for CI (GitHub Actions first, then Jenkins).
- Manual: exploratory testing, visual and usability review, screen reader and keyboard review, one-off defect reproduction.
- Not now: cross-browser matrix (start with one browser), performance, security scanning (ZAP is a stretch item).
- Run limits: 2-3 parallel browsers locally, one stack at a time.
