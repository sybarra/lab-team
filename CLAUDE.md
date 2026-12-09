# lab-team

**Purpose:** Team coordination for the Conduit QA home lab: roster, process, strategy, results, decisions, status.
**Owner:** Team Lead (main session). QA writes `strategy/` and `results/`; DevOps writes `process/environments.md` and `pipeline.md`.

## Layout
- `ROSTER.md` roles and doc owners
- `.claude/agents/` agent definitions (dev, qa, devops)
- `process/` brief, workflow, environments, pipeline
- `strategy/` test strategy
- `results/` `YYYY-MM-DD-<suite>.md`
- `decisions/` `NNNN-<title>.md`
- `STATUS.md` updated at the end of each session

## How to run
Docs only. Nothing to build.

## Rules
- Changes go through PRs: branch `<role>/<issue#>-<name>`, link the issue, conventional commits.
- A PR isn't done until affected docs are updated (or an issue is filed).

## Don't read
Other repos' node_modules, dist, build output, test reports, lock files.
