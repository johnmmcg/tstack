---
name: babysit-pr
description: Monitor a pull request through review and CI. Use when the user asks to monitor, watch, or babysit a PR.
---

# Babysit PR

## Waiting

Never write your own polling or `sleep` loop. Use one watcher per PR:

- **In T3 Code:** Handle current checks and comments first, then call
  `watch_pull_request` and end your turn. Call `unwatch_pull_request` before
  handing off, blocking, or asking the user a question. Only the thread that
  owns the PR watches it: a delegated child (a reviewer, a review-loop round,
  any subagent or `delegate_task` child) never calls `watch_pull_request`.
- **In the Claude desktop app** (`mcp__ccd_pr__*` tools): Handle current checks
  and comments first, then call `get_status` and, if it names another PR or
  none, `bind_pr`. Turn on Auto-fix with `set_monitor` and end your turn. The
  app wakes you on CI failures, conflicts, and comments. Never turn on
  auto-merge unless the user asked.
- **Anywhere else:** Run `scripts/pr-wait <pr> [--repo owner/name] [--until ready|green|any-change]`
  from this skill's directory (exit 0 = ready/merged, 1 = needs action, 2 = bad
  input).

If a wake needs no action, end your turn silently (never post "still waiting").
If watching fails on GitHub rate limits, check
`gh api rate_limit --jq .resources.graphql` and use REST endpoints
(`gh api repos/<owner>/<repo>/pulls/<n>` and `.../commits/<sha>/check-runs`)
when GraphQL is low.

## Reviews and CI

- Act only on checks and comments newer than the latest push. Verify every bot
  finding against the code before changing anything, and separate real breaks
  from CI flakes.
- Read `.macroscope/check-run-agents/*.md` if present before replying to
  Macroscope findings.
- CodeRabbit is advisory: fix real bugs it catches, but never wait for it or
  hold a merge on it.
- Dismiss false positives or low-value asks with a written reason and resolve
  the thread (`leaving-pr-comments`).
- Keep the PR small: prove each fix, keep a permanent test only if it clears
  the repo's testing bar, and prefer deleting or narrowing code. If review
  fixes start growing the PR meaningfully, stop immediately and check with the
  user.

## Local gate (no CI on PRs)

Some repos run no CI or review bots on PRs. Their CLAUDE.md or AGENTS.md says
local checks are the merge gate instead. Then a watcher has nothing to wait
for (`pr-wait --until green` never ends), so babysit the gate yourself:

1. **Build the exact tree that will land.** Fetch, then use a worktree at the PR
   head merged with the latest base. For a stacked PR, merge in the PRs below it
   first.
2. **Run the documented checks there.** Run long suites (e2e, builds) in the
   background (`run_in_background`), and in T3 Code pass the task ID to
   `t3_background_wait` so the thread stays in Working until they finish. Follow
   the repo's rules on how many suites may run at once, and wait for a slot
   rather than killing other runs.
3. **Review stands in for the bots.** Use the `review-loop` skill on the diff.
4. **Record the result in the PR description**: which checks passed, on which
   head and base. Edit the description instead of posting a comment.
5. **Run it again** after every push, and whenever the base moves and touches
   this PR's files (`git fetch`, then
   `git diff --name-only <old-base> origin/<base>` intersected with the PR's
   files).

Humans can still comment, so keep one watcher for news
(`watch_pull_request` in T3 Code, `pr-wait --until any-change` elsewhere), but
only the local gate decides whether the PR is ready.

## Base branch and merge

- Run `git fetch` and check `main` before calling the PR ready or merging
  (`watch_pull_request` alerts on conflicts, not `BEHIND`). Rebase if `BEHIND`,
  `DIRTY`, or if new base commits touch this PR's files.
- If another PR makes this one obsolete, unwatch, report it, and ask before
  closing unless closure was authorized.
- Merge only if explicitly requested; otherwise unwatch and report that the PR
  is ready.
