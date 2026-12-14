# Status

Owner: Team Lead. Updated at the end of each session.

## Last session
Purpose: date and what was done.

2026-12-09: Task 4. Wrote workflow.md, doc skeletons and a draft test strategy.

## Open PRs and issues
Purpose: what is waiting, with links.

- Task 4 PRs: the open PR in this repo, [conduit-app#2](https://github.com/sybarra/conduit-app/pull/2), [conduit-tests#2](https://github.com/sybarra/conduit-tests/pull/2).
- No issues yet (Task 5).

## Blocked or failed
Purpose: what didn't work and why.

Nothing.

## Next for Steve
Purpose: actions only Steve can take.

- Review and merge the Task 4 PRs.
- Decided 2026-12-14: API tests target the RealWorld spec, with known gaps marked as expected failures. Where the spec is silent on a case, hold off and record it as a spec gap; see roadmap item 7.
- Confirmed 2026-12-14: P1 is server errors on valid requests plus auth/ownership failures; UI tests start in Chromium only.

## Next session
Purpose: the single task to start with.

Task 5 (labels and issues). Also check `offset`: `backend/controllers/articles.js` multiplies it by `limit`, which looks like a spec deviation (code reading only; check how the frontend sends it).
