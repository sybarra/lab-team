# Status

Owner: Team Lead. Updated at the end of each session.

## Last session
Purpose: date and what was done.

2026-12-15: Task 5. Created 13 labels on all three repos. Enabled issues on conduit-app (fork, with Steve's OK). QA reproduced the defects against Node + throwaway Postgres and filed the issues. Lead filed the roadmap issues.

## Open PRs and issues
Purpose: what is waiting, with links.

- conduit-app: [#3](https://github.com/sybarra/conduit-app/issues/3) POST /api/articles without tagList, 500 (P1); [#4](https://github.com/sybarra/conduit-app/issues/4) PUT /api/user without password, 500 (P1); [#5](https://github.com/sybarra/conduit-app/issues/5) DELETE returns 200 not 204 (P2); [#6](https://github.com/sybarra/conduit-app/issues/6) offset multiplied by limit (P2, needs backend and frontend change together).
- conduit-tests: [#3](https://github.com/sybarra/conduit-tests/issues/3) spec-conformance tracking issue.
- lab-team: [#3](https://github.com/sybarra/lab-team/issues/3) Phase 1 Compose (`steve-writes`); [#4](https://github.com/sybarra/lab-team/issues/4) Phase 2 Playwright suite; [#5](https://github.com/sybarra/lab-team/issues/5) revisit spec gaps.
- PR: this status update.

## Blocked or failed
Purpose: what didn't work and why.

Issues were disabled on conduit-app (forks default to off). Enabled 2026-12-15 with Steve's approval.

## Next for Steve
Purpose: actions only Steve can take.

- Review and merge the status PR.
- Phase 1 (lab-team#3): write the Dockerfile(s) and Compose file.
- Decided 2026-12-14: API tests target the RealWorld spec, known gaps as expected failures; spec-silent cases are held for roadmap item 7. P1 = server errors on valid requests plus auth/ownership failures; UI tests Chromium only.
- Optional: delete merged Task 4 branches; unused GitHub default labels (`bug`, `invalid`, ...) can be removed.

## Next session
Purpose: the single task to start with.

Dev fixes conduit-app#3 and #4 (P1), each in its own PR. Then QA adds regression tests once the Phase 1 environment exists.
