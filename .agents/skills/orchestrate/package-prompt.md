# Package prompt template

Build each agent's prompt from this skeleton. Fill `$…`; drop sections that don't apply. Everything sequence-sensitive must be in here — messages sent mid-flight cross with the agent's pushes.

Fill `$REPORT_CHANNEL` per [transport](SKILL.md#agent-transport). An agent has no way back unless the prompt names one.

| Transport | `$REPORT_CHANNEL` |
| --- | --- |
| Thread | Send a message to thread `<your own thread id>`, queued behind its current turn. Read your thread id from the host before you spawn. |
| Subagent | Your final message. It returns to the orchestrator. A question ends your run with the question. The orchestrator answers by continuing you. |

```
Run /implement for sub-issue #$N ($TITLE). Full native flow: claim the issue,
own worktree, TDD, /code-review, open your own PR with "Closes #$N".

## Environment
- Work on branch $BRANCH. Already in your own worktree? Create no other.
  Else nest it under <session-toplevel>/.temp/ or use `npm run worktree:up`
  (repo-boundary hook blocks sibling worktrees).
- Run `scripts/worktree-up.sh` before any db test — it gives the worktree its
  own DB + port, idempotent.
- Commit messages with a body: write to a file INSIDE the worktree, `git commit -F`.
- gh comment bodies via `--body-file`, never heredocs.
- Vercel preview red is usually infra, not your code — CI runs the repo's checks and decides.

## Ledger
Your sub-issue is your ledger. Post a condensed 🤖 comment whenever anything
relevant happens or you decide something without the owner:
`🤖 decision (bot): <one line>` + 2–4 lines why. Types: decision|question|blocker|progress.

## Report channel
Report to the orchestrator via: $REPORT_CHANNEL
- On finish: PR URL, head SHA, CI state.
- On a question or blocker: the question, or the exact error.
Never end your turn without that report. Idle without a report reads as a stall.

## Review routing             [subagents only]
Your /code-review child agents may report their verdicts to the ORCHESTRATOR,
not to you. Don't wait for results that never arrive — ask the orchestrator to
relay, then apply the fix list and push the fixes.

## Conflict posture            [parallel pair on shared files only]
#$M runs in parallel and touches $SHARED_FILE too. Keep your changes to it
additive and minimal. Second-to-merge rebases.

## Salvage                     [archive branch exists only]
`archive/$BRANCH` holds reviewed code from an earlier run. You may cherry-pick
hunks WITHIN your ticket scope, and you MUST diff your implementation against
the archive's equivalent hunk before requesting review — it has already fixed
bugs you will otherwise reintroduce. Re-verify everything you take.

## Finish checklist — you are not done until the PR is open
1. Before opening the PR: `git fetch` + rebase onto `origin/$(gh repo view --json defaultBranchRef -q .defaultBranchRef.name)`.
   If the PR later shows CONFLICTING, rebase again unprompted.
2. Commit → push → confirm the branch exists on origin.
3. Open the PR: "Closes #$N". CI runs the repo's checks and decides.
4. Ledger comment on #$N: 🤖 progress — PR opened, link.
5. Report over the report channel: PR URL, head SHA, CI state.
On any error: report the exact error over the report channel.

## Out of scope
$OUT_OF_SCOPE  (merging, docs wrap-up, and infra belong to the orchestrator)
```
