---
name: council
description: Trigger this if the user says 'council'.
---

# Council

Before auditing, address outstanding PR comments, fix known issues, and run
checks (skip fixes to code being replaced).

Run three read-only delegates in parallel. This fork is Claude-only, so the
council is three Claude models at high effort: Opus, Fable, and Sonnet, or
whichever Claude models the user names.

Three Claude models share more blind spots than three providers would, so give
each one a lens as well as the shared request:

- **Opus: correctness.** Bugs, broken callers, wrong behavior in the intended
  case.
- **Fable: the user's goal.** Does the change do what was asked, and nothing
  more? Flag scope creep and missing pieces.
- **Sonnet: the reader.** Is it simple, idiomatic for this repo, and easy to
  maintain? Prefer findings that delete code.

Each delegate still reports anything serious outside its lens.

Start them with the Agent tool, all three in one message so they run in
parallel: `subagent_type: "general-purpose"`, `model: "opus"` / `"fable"` /
`"sonnet"`, `effort: "high"`. Do not use a fork; forks inherit your context and
your conclusions. In T3 Code, the same native Agent tool works (a Claude child
needs no `delegate_task`). If a model is unavailable, report it instead of
substituting.

For code reviews or `council N`, ask each delegate for a score out of 10. Tell
them to flag low-value or redundant tests and not deduct points for missing
permanent tests on narrow fixes or UI polish when proof is provided.

## Running rounds

- Verify each delegate's findings against the code as results arrive, but do
  not edit files until all delegates finish the round.
- Fix real bugs and run fresh rounds until every delegate hits `N/10` (or is
  satisfied).
- Fight scope creep: never add tests or helpers just to chase nits or higher
  scores. If the PR size starts to grow meaningfully from review changes, stop
  immediately and check with the user.

## Reporting

Report all results in the thread. If a PR is open, edit the PR description (do
not post a comment) to place this table before the final attribution line:

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Claude Opus (correctness) | 7/10 | 9/10 |
| Claude Fable (goal) | 8/10 | 10/10 |
| Claude Sonnet (reader) | 7/10 | 9/10 |
```

Write `no score` if a delegate omits one; never invent a score.
