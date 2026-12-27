# 0012 – `dev` branch for testing, one-click release to `main`

- **Status:** accepted
- **Date:** 27 Dec 2026
- Replaces the part "retire the `dev` branch" of #210 (17 Dec 2026).

## Context
Until now every green `claude/*` pull request was merged straight into `main`, and `main` is what
`rooted.appwrite.network` shows. The owner wants to test first and decide personally what is released
(owner, 27 Dec 2026, see `docs/history.md`). The release should take one click, not a series of steps.

## Options
1. Keep only `main`, but stop auto-merge: every pull request waits for the owner. Many clicks.
2. `dev` for testing, `main` for releases; a workflow keeps one release pull request `dev → main`.
3. Release tags or a deploy button instead of a branch. Appwrite builds branches, not tags, so this
   needs extra deploy logic.

## Decision
Option 2, with the fewest moving parts:
- AI works on `claude/*` branches with pull requests into **`dev`**. `auto-merge.yml` squash-merges
  them into `dev` when all checks are green. It never looks at pull requests into `main`. Changes to
  the check rules (workflows, scripts, review rules, agent settings, `CLAUDE.md`, `scripts/check.ts`,
  changed tests) still need a person, also into `dev`: they change the gate itself.
- `release-pr.yml` keeps **one** pull request "Release: dev → main" up to date after every push to
  `dev` (and after every merge by `auto-merge.yml`). Its text lists the changes since the last release
  and links the dev preview.
- The **owner** merges it with **"Create a merge commit"**. That is the release. A merge commit (not
  squash) keeps the history of `dev` and `main` shared, so the next release pull request has no
  conflicts. The ruleset of `main` allows only merge commits; the ruleset of `dev` only squash.
- GitHub cannot limit which branch a pull request into `main` comes from. So: the check `approval`
  and the workflow "Release source" (runs in the version of `main`, so a pull request cannot change
  it) fail every pull request into `main` whose head is not `dev`; `auto-merge.yml` never merges into
  `main`; `.claude/settings.json` forbids agents to push to `main` or merge with a merge commit
  (merging without asking is allowed only with squash, which `main` refuses); and
  `CLAUDE.md` says so.
- `dev` is the default branch (new pull requests target it). Trusted files (Kanban script, AI review
  rules and agent settings) are still read from `main`, the state the owner approved.
- Version releases (tags `vX.Y.0`) are made only after a merge into `main` (`release.yml`), never by
  hand, so a version is never tagged before its work is on `main`.
- Appwrite builds `main` into `rooted.appwrite.network` (live) and `dev` into a dev preview
  (`rooted-dev.appwrite.network`), both in the test project.

## Consequences
- Easier: the owner sees everything on the dev preview first and releases with one click.
- Harder: changes reach live only after the owner's merge. Issues are closed when their work reaches
  `dev`; their version is released when it reaches `main`.
- Changes to the rules and scripts take effect for the AI review and the Kanban automation only after
  the next release (they are read from `main`).
- Decide again if the release pull request is not merged for weeks (then `dev` and `main` drift apart),
  or if Appwrite cannot build the dev preview.
