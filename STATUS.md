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
- Decide: should API tests target the RealWorld spec (including its error shape and no `followersCount`) or the app's current behavior? Recommendation: the spec, with known gaps marked as expected failures.
- Confirm test strategy assumptions: P1 is server errors plus auth/ownership; one browser to start.

## Next session
Purpose: the single task to start with.

Task 5 (labels and issues). Also check `offset`: `backend/controllers/articles.js` multiplies it by `limit`, which looks like a spec deviation (code reading only; check how the frontend sends it).
