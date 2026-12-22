---
name: review-loop
description: Use when the user says "review loop" (or "sol loop", its upstream name).
---

# review-loop

Have a fresh Claude reviewer, with none of your context, review your code in a
loop before (or after) opening a PR. Upstream calls this skill `sol-loop`.

Make the smallest possible changes to satisfy the reviewer. Push back on scope
creep. If the PR size starts to grow meaningfully from review changes, stop
immediately.

## Reviewer

Use Claude Opus at high effort, unless the user names another Claude model.
Start it with the Agent tool (`subagent_type: "general-purpose"`,
`model: "opus"`, `effort: "high"`, `run_in_background: false`), or in T3 Code
with `delegate_task` with `role: "review"` on the `claudeAgent` provider. Never
use a fork: a fork inherits your context and reviews your reasoning instead of
the code. One reviewer at a time, except the second reviewer below; neither
starts subagents. An error or empty reply is not approval.

## Budget

- Up to 3 rounds (up to 5 for security, auth, permissions, data loss, or
  concurrency, or if the user asks).
- Stop early if a round only has nits, or if your edits are only docs,
  comments, formatting, or deleting redundant tests.

## 1. Scope

Check `git status --short` and keep unrelated changes out of scope (stop and
ask if they overlap). Find the base commit (`git merge-base HEAD
origin/<base-branch>` after `git fetch origin`, or `HEAD` for uncommitted work
only). Run the relevant checks before sending for review, and keep the
runner's own result lines: a reviewer can't check "tests pass".

## 2. Review brief

Send this brief in round 1:

```
Review only. Do not edit, commit, push, comment on PRs, or start subagents.
Repo: <abs path>
Base: <sha> (diff with `git diff <base> [-- <paths>]`, plus untracked files in `git status --short`)
Intent: <1-2 sentences>
Out of scope: <scope>
Checks: <the runner's result lines, pasted, not summed up; note missing or pre-failing>

Read surrounding code. Find real bugs, broken callers, or mismatches with intent.
Skip style unless it hides a bug. Favor the smallest change.
Flag unneeded code, guards, or low-value tests (say whether to delete, trim, or fold).
Do not ask for tests on rare edge cases, UI polish, or nits. Only ask for a test if you name the realistic regression and why existing checks miss it.

Severity: blocker (intent is broken), should (real bug callers will hit), nit (everything else).
Reply format:
VERDICT: APPROVE or CHANGES
S1 [blocker|should|nit] <file>:<line> <issue>. Fix: <suggestion>
```

### Second reviewer

For money, security, auth, permissions, data loss, or concurrency, start a
second reviewer in round 1, at the same time as the first, with the brief
below. It gets no intent: it works out what the change does from the diff.
Merge the two lists, dropping repeats, before you handle them. On 49 old PRs
that later needed a fix, the two briefs caught different bugs: 10 and 11 of
28 each, 13 together.

```
Review only. Do not edit, commit, push, comment on PRs, or start subagents.
Repo: <abs path>
Base: <sha> (diff with `git diff <base> [-- <paths>]`, plus untracked files in `git status --short`)
Checks: <the same result lines>

Nobody has told you what the change is for. Work it out from the diff.
Every question is worded so that "yes" means a defect. Open the callers, the
sibling files and the other side of each call. Answer "yes" only when you can
name the lines and a concrete case a real user or caller will hit. A guess, a
style point, a missing test or a rare edge case is a "no".

1. Two copies: does it change a rule, limit, constant or format while another copy keeps the old one?
2. Missed sibling: does it add a rule to one route, page, layout or action while another that needs it goes without?
3. Broken name: does any line use a name, selector, event, flag or file that the change removed, renamed or never set up?
4. Wrong order: does code look something up, measure it or attach to it before it exists, or after it moved?
5. Stopped halfway: if a call fails, hangs or the process dies between two steps, does something stay stuck or never get finished by a retry?
6. Twice or at once: if it runs twice, or two run together, is something done twice, clash or leak?
7. First time: does it fail for something new: no id yet, no rows, a missing folder, a new device, the first day?
8. Dead control: does a button, link, field or key it adds or touches not work: covered, no tap, focus lost, input cut off?
9. Overridden: does a new style, default or setting beat a more specific one, or lose to one?
10. Leak: does a secret or personal value reach a log, report, URL or message?
11. Wrong data: does a merge, count, sum or query count the wrong thing, drop the newer value, or read far more rows than it needs?
12. Written rule: does it break a rule in the repo's docs or in comments on the code it touches? Quote it.
13. Outside world: does it rely on a browser, host or service doing what it doesn't, or send the same thing from two environments?
14. Checks: do the result lines show a failure in code this change touches?

Reply format:
VERDICT: APPROVE or CHANGES
Q<n> [blocker|should|nit] <file>:<line> <issue>. Case: <who does what, and what goes wrong>
```

## 3. Handle findings

Verify each finding and its severity yourself. Rare edge cases, other paths,
or bare "add a test" asks are nits no matter how they are labeled.

- **Agree:** Make the smallest fix (prefer deleting or narrowing code over
  adding helpers, caches, or options) and prove it works. Keep a permanent test
  only if it clears the repo's testing bar.
- **Disagree:** Reply with concrete evidence (`file:line`, test, or output).
- **Nit or out of scope:** Decline in one line and note it as a follow-up.

Do not agree just to end the loop. Re-run checks and `git diff --shortstat
<base>`. If the PR grew meaningfully from review changes, stop immediately and
check with the user before doing more.

## 4. Follow-up rounds

Run another round only if a blocker or `should` is still open, or if behavior
code changed after the last review.

Start a fresh reviewer each round; one that remembers its last round goes easy
on it. Send the original brief, what you fixed or disputed (with evidence), and
the diff since the last round. Ask the reviewer to check only open findings and
changed code, and mark each old ID as `resolved` or `still open: <reason>`.

## 5. Finish

- **Approved:** No open blockers or `should` items on the current diff.
- **Stuck or out of rounds:** An item still disputed after two replies, or the
  round limit. Summarize both sides in 2-3 lines each and let the user decide.
  Hitting the round limit is not approval.

Do not push during the loop. Push after approval only if asked. When pushing to
a PR, add above the model blurb:

`Reviewed with review-loop: <N> rounds with <model display name>. Verdict: approved.`

Summarize: rounds, model used, diff size before/after, what changed, declined
findings, and whether you pushed.
