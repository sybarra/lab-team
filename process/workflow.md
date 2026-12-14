# Workflow

How work moves from idea to merged, for all three repos.

## Flow
Purpose: the one path every change takes.

1. **Issue.** All work starts as an issue in the repo it changes, with a `role:`, `type:` and priority label.
2. **Plan.** The owning role posts a short plan; Steve approves it before work starts.
3. **Branch.** `<role>/<issue#>-<short-name>` from up-to-date `main`.
4. **Commit.** Prefix with `feat:`, `fix:`, `test:`, `docs:` or `chore:`.
5. **PR.** Links its issue (`Closes #N`, or `Refs #N` if it doesn't finish it) and says how it was verified.
6. **Review.** Steve reviews. DevOps also reviews any Docker, pipeline or infra file.
7. **Merge.** Steve merges. Agents don't push to `main` or merge unless Steve asks for that specific PR.

## Lanes
Purpose: keep building, testing and infrastructure independent.

- Dev doesn't edit tests; QA doesn't fix app code. Out-of-lane work becomes an issue for the owning role.
- Steve writes Dockerfiles, Compose files, GitHub Actions workflows, Jenkinsfiles and AWS infrastructure (`steve-writes` label). DevOps explains and reviews, and writes one only when told "write it" for that file.
- Roles and doc owners: [../ROSTER.md](../ROSTER.md).

## Labels
Purpose: make the backlog filterable.

| Group | Values |
|---|---|
| Role | `role:dev`, `role:qa`, `role:devops`, `role:lead` |
| Type | `type:bug`, `type:test`, `type:docs`, `type:infra`, `type:process` |
| Priority | `P1` blocks work or loses data/security; `P2` wrong behavior; `P3` minor or cosmetic |
| Other | `steve-writes` |

## Definition of ready
Purpose: what an issue needs before anyone starts it.

- Says what is wrong or wanted, and why.
- Has checkable acceptance criteria (bugs: the defect shape below).
- Has role, type and priority labels.
- Dependencies are done or linked.

## Definition of done
Purpose: what a PR needs before it can be merged.

- Acceptance criteria met, with the verification stated in the PR.
- Existing checks pass; a bug fix has a test or a linked `type:test` issue for QA.
- Docs updated (see doc-update rule).
- No secrets, personal data or generated output committed.

## Defect workflow
Purpose: get a defect from found to verified.

1. QA (or whoever finds it) reproduces it and files one issue per defect: summary, steps to reproduce (curl or UI), expected, actual, severity, spec reference.
2. Dev fixes it in a PR that links the issue with `Refs #N`.
3. Steve merges.
4. QA verifies on `main`, adds or updates the test, and closes the issue. If it still fails, QA comments with the evidence and it stays open.

## Doc-update rule
Purpose: keep docs true.

A PR isn't done until the docs it affects are updated in the same PR, or a linked issue is filed for them.

## Session habits
Purpose: control token use.

- One task per session; update [../STATUS.md](../STATUS.md) at the end.
- Spawn an agent only when the work is worth the startup cost.
- Stop and report after two failed attempts.
