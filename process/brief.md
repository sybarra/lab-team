# Project brief

Working brief for the lab. Roles are in [../ROSTER.md](../ROSTER.md); ground rules are summarized there and in the CLAUDE.md files.
Once Task 4 writes workflow.md and the other docs, those take precedence over this file.

## Goals (priority order)
CI/CD and quality gates (GitHub Actions, then Jenkins); testing AI/LLM features; AWS; test execution cost; Docker and ephemeral environments; API and contract testing; SQL and test data; hands-on coding.

## Ground rules
- Steve writes Dockerfiles, Compose files, workflows, Jenkinsfiles and AWS infra. DevOps explains, reviews and points to docs; writes such a file only when told "write it" for that file. If a task needs one, stop and tell Steve. Steve also writes the learning files.
- Steve approves plans before work starts and merges PRs.
- Token budget is the main constraint: one task per session, flag good /clear points, spawn agents only when worth it, never read node_modules/dist/build output/test reports/lock files unless asked, send long output to a file and read the failing part, prefer short plans and diffs, stop and report after two failed attempts.
- Ask before: creating repos, pushing to main, changing repo settings, deleting branches/issues, anything that costs money.
- Sandbox: Docker Sandboxes microVM. One stack at a time, 2-3 parallel browsers. GitHub auth is proxy-managed: never `gh auth login`, never print the token. Check with `gh api user --jq .login`.

## App facts (don't rediscover)
- Installs, builds and runs on current Node with Postgres. No Docker files. Only three Vitest helper unit tests (not yet run); no API or UI tests.
- `backend/.env.example` targets MySQL and has a `LOGGGIN` typo; set `DEV_DB_DIALECT=postgres`.
- Start the app once before seeding (`sequelize.sync({ alter: true })` adds association columns), else `column "userId" of relation "Articles" does not exist`.
- Official RealWorld Hurl tests (gothinkster/realworld specs/api/) fail on all 13 files.
  - Format gaps: extra `followersCount`; errors shaped `{"errors":{"body":[...]}}` instead of per-field.
  - Real defects: `POST /api/articles` without `tagList` -> 500 (`tagList is not iterable`); `PUT /api/user` without password -> 500 (data and salt arguments required); `DELETE /api/articles/:slug` -> 200 with body instead of 204.
- Local tooling: node 24 and npm installed via apt; no psql (Postgres runs in a throwaway container).

## First-session tasks
1. Check environment. **Done**
2. Set up repos. **Done**
3. Create the team. **Done**
4. **Done** (PRs open). Doc skeletons: headings plus a one-line purpose per section for every doc below. Fill in `process/workflow.md` properly. QA drafts `strategy/test-strategy.md` (about one page).
5. Issues: create labels on all three repos. QA reproduces each real defect with curl (app on Node + throwaway `postgres` container, not Compose; remove it after) and files one issue each, plus one tracking issue for spec-conformance gaps. Lead files Phase 1 and 2 issues, `steve-writes` on Docker/Compose items.
6. Update STATUS.md, open PRs for everything, short summary (created, PR links, issues, what failed, what Steve does next). Then stop.

## Docs (beyond owners listed in ROSTER)
- `process/workflow.md`: issue -> branch -> PR -> review -> merge, definition of ready and done, defect workflow, doc-update rule.
- `process/environments.md`, `process/pipeline.md` (DevOps).
- `strategy/test-strategy.md`: scope, risks, layers (API, UI, contract, accessibility, performance later), data approach, entry/exit criteria, automated vs not.
- `results/YYYY-MM-DD-<suite>.md`, `decisions/NNNN-<title>.md`, `STATUS.md` (end of each session).
- `conduit-app/docs/user-guide.md`, `docs/api-notes.md` (Dev).
- Doc-update rule: a PR isn't done until affected docs are updated in the same PR, or a linked issue is filed.

## Conventions
- Branch `<role>/<issue#>-<short-name>` (`0` used before issues existed). PR links its issue. Commits: feat:, fix:, test:, docs:, chore:.
- Labels: `role:dev|qa|devops|lead`, `type:bug|test|docs|infra|process`, `P1|P2|P3`, `steve-writes`.
- Defect issue shape: summary, steps to reproduce (curl or UI), expected, actual, severity, spec reference.

## Roadmap (planning only)
1. Steve containerizes app + Postgres with Compose.
2. QA builds Playwright TS suite (UI + API), data builders, DB checks, axe.
3. CI with GitHub Actions, then Jenkins in a separate sandbox.
4. LLM feature in Conduit plus evaluation suite in CI.
5. AWS: local emulator first, then a real account.
6. Stretch: contract tests, k6, ZAP, MCP server, local Kubernetes.
7. After setup is working: revisit spec gaps (cases where the RealWorld spec doesn't say what the app should do). Decide how to document them and demonstrate a solution. Until then, tests follow the spec and don't guess.
