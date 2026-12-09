# Team Roster

Steve is product owner and reviewer. He approves plans, merges PRs and writes the learning files himself.
All agent work goes through PRs. Branches: `<role>/<issue#>-<short-name>`. See [process/workflow.md](process/workflow.md).

## Active

| Role | Model | Owns | Does | Doesn't |
|---|---|---|---|---|
| Team Lead (main session) | sonnet | lab-team | Plans, routes work, keeps roster/process current, writes decision records, summarizes status | Role work an agent owns |
| Dev | sonnet | conduit-app | Bug fixes, testability (data-testid, seeding endpoint), app config, end-user docs | Edit tests; write Docker/pipeline files |
| QA | sonnet | conduit-tests | Test strategy and design, Playwright UI/API tests (TypeScript), data builders, defect issues, result summaries | Fix app code; write pipeline files |
| DevOps (coach) | sonnet | none (advises on all repos) | Explains Docker, Compose, GitHub Actions, Jenkins, AWS; reviews Steve's files; checks pipeline runs | Write/edit Dockerfiles, Compose, workflows, Jenkinsfiles or infra unless Steve says "write it" for that file |

Agent definitions: [.claude/agents/](.claude/agents/).

## Planned (not created)

- **Senior QA** (opus): escalation for test design/repair problems QA can't solve after two attempts.
- **Domain Expert**: answers "how should the app behave" from code, spec, issues and git history.
- **QA split**: QA may later divide into test design, automation and maintenance.

## Doc owners

| Doc | Owner |
|---|---|
| ROSTER.md, process/workflow.md, decisions/, STATUS.md | Team Lead |
| process/environments.md, process/pipeline.md | DevOps |
| strategy/test-strategy.md, results/, conduit-tests/README.md | QA |
| conduit-app/README.md, docs/user-guide.md, docs/api-notes.md | Dev |

Separation of duties: an agent that finds out-of-lane work files an issue for the right role.
