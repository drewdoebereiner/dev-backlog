# dev-backlog

A Claude Code skill that runs a nightly coding pass on your Linear backlog -- picks up Todo tickets, implements them, opens PRs, and moves tickets to In Review. Maximum 5 tickets per run.

## What it does

Fetches unstarted tickets from your Linear team ordered by priority, syncs the repo, implements each ticket on its own branch, runs tests, opens a PR targeting `dev`, and moves the Linear ticket to In Review. Stops cleanly after 5 tickets or if any blocking condition is hit.

## Installation

```bash
cp -r dev-backlog ~/.claude/skills/
```

Then invoke it in Claude Code with `/dev-backlog`.

## Usage

```
/dev-backlog
```

Run it nightly or on demand. The agent processes up to 5 tickets per session and stops safely if it hits dirty working trees, diverged branches, ambiguous specs, or pre-existing test failures.

## Requirements

- `LINEAR_API_KEY` -- Linear personal API token
- `PROJECT_ROOT` -- absolute path to your repo
- `LINEAR_TEAM_NAME` -- your Linear team name (used to look up the team ID)
- `gh` CLI authenticated to GitHub
- `upstream` git remote pointing to your org repo (PRs are pushed there, never to a personal fork)
- `jq` and `curl` available in PATH

## License

MIT
