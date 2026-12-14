# How we work

## Branches
- `main` is always deployable. Nobody pushes to it directly.
- One short branch per issue: `feat/12-health-endpoint`, `fix/30-upload-timeout`, `chore/41-ci`, `docs/8-workflow`. The number is the issue number.

## Pull requests
- Open a PR early. Its description says `Closes #12` (or `Closes Tagwuid/planning#12` for an issue in another repo). Merging it closes the issue.
- One approval is needed. Ask a teammate for review on the PR.
- Once CI exists, it must pass.
- We only squash merge. The PR title becomes the commit, so write it like a commit message.
- The branch is deleted after merging.

## Commit messages and PR titles
`feat: …` new feature · `fix: …` bug fix · `chore: …` setup or upkeep · `docs: …` writing

## Secrets
Never commit a key, password or token. Use `.env` locally (it's ignored) and the cloud's secret store in production. `.env.example` holds only placeholders. Push protection blocks most secrets, but don't rely on it.

## Everything is public
All our repos are public: anyone can read the code, issues and PRs. Keep private talk in Slack.

## The board
Every issue is on the org project board. Status: Backlog → Todo → In progress → In review → Done. Move your issue to In progress when you start.

## Sprints
Two weeks each. Planning on day 1, a daily standup in Slack (yesterday, today, blockers), review and retro on the last day.
