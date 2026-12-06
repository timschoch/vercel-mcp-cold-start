---
name: factory-usage
description: How to work with the software factory that turns issues into PRs. Use to start a factory run, read its labels or result, answer the agent of a run, change or add a workflow, edit factory.json, or update .factory/. Use in any repo with a .factory/ folder, or when a task names an agent:* or factory:* label.
---

# Factory usage

The factory ([timschoch/factory](https://github.com/timschoch/factory)) takes an issue or PR of a repo with `.factory/` and returns commits on a PR. A trigger label starts a run. The agent works in a sandbox; the worker pushes, opens the PR, sets labels and posts comments. GitHub is the only state: labels, comments, review threads.

## Live data

Read the file, never a copy from memory. Paths from the repo root.

| Need | Source |
| --- | --- |
| Labels the worker sets | `LABELS` in `.factory/labels.mjs` |
| Trigger labels | `trigger.label` of each workflow that is on, see [Workflows](#workflows) |
| Labels on GitHub | `gh label list` |
| Default workflows | `.factory/workflows/<name>/<name>.yaml` (settings), `<name>.md` (task prompt) |
| This repo's patches and custom workflows | `factory/workflows/<name>/` |
| Workflow fields, defaults, merge | `.factory/workflows.mjs` (`DEFAULTS`, `resolveWorkflows`), `.factory/README.md` section Workflows |
| Tier and sandbox settings | `factory.json`, fields in `.factory/factory.schema.json` |
| Checks and hooks | `.factory/README.md` |
| `.factory/` version | `.factory/VERSION` |
| Run results and reasons | [results.json](https://github.com/timschoch/factory/blob/main/systems/worker/results.json) |
| How a run goes, in detail | [run-workflow.md](https://github.com/timschoch/factory/blob/main/systems/worker/run-workflow.md) |

## Workflows

A workflow is one kind of work. Its settings resolve in this order, each a JSON Merge Patch (objects merge by key, lists and values replace, `null` removes a key):

1. Default: `.factory/workflows/<name>/<name>.yaml`
2. Tier patch: `.factory/workflows/<name>/<name>.<tier>.yaml`, if the release has one
3. Repo patch: `factory/workflows/<name>/<name>.yaml`

Defaults: `triage`, `implement`, `review`, `merge`, `update`, `lint-ratchet`. A trigger label starts with `agent:` (work on the repo) or `factory:` (the factory's upkeep of the repo). Each yaml's `description` says what it does, `trigger` what starts it, `to` where the work goes next.

`to` picks the next workflow: the worker adds its trigger label. `person` ends the chain with `ready-for-human`.
`to` is a map, target → `{}` or `{ when: <text> }`. Patch one target: `to: { person: { when: The issue needs a decision or facts only a person has, needs a person's hands, changes the UI, or is not worth doing. } }`. A patch replaces the whole `when`: keep the default cases. Triage checks `person` first, so its `when` is the bar for a person. Remove one: `implement: null`. Never a bare `review:`: YAML reads it as `null`.

## Start a run

- Add the trigger label: `gh issue edit <n> --add-label agent:implement`, or `gh pr edit` for a PR. The workflow's `trigger.on` must hold `issue` or `pr`.
- The issue body and its comments are the task. Write them as the spec.
- An issue runs on branch `factory/issue-<n>`. An issue with an open or merged PR is skipped: label the PR.
- One run per issue or PR at a time; a second label waits in line.
- An issue with an open "blocked by" issue gets `agent:waiting` and starts when the last blocker closes. A blocker in another repo never wakes it: add the trigger label again.
- Fix old Ratchet violations by hand: open an issue and add `agent:lint-ratchet`. One PR of at most 10 files. A rule that needs a person gets a `factory:decision:lint-ratchet` issue; the workflow skips the rule until it closes.
- Each PR a workflow opens carries `factory:workflow:<name>`. `factory:workflow:` and `factory:decision:` labels start no run.
- Merge a PR a person reviewed: `gh pr edit <n> --add-label agent:merge`. Needs write access. The agent fixes a merge conflict, the worker waits for `verify` and squashes. A draft keeps the label until marked ready. Red `verify` or an unfixable conflict: `ready-for-human`.
- Workflow and `factory.json` changes take effect only once merged. The worker reads `factory.json` from the default branch; workflows too, for a PR from its base branch.

## Labels during a run

```mermaid
stateDiagram-v2
  [*] --> waiting: open blocker
  waiting --> running: last blocker closed
  [*] --> running: trigger label
  running --> next: to names a workflow
  running --> person: to is person
  running --> blocked: timeout, failure, cancel, error
  next --> running
```

- `agent:running`: a run works on it.
- `agent:waiting`: waits for its blockers.
- `ready-for-human`: a person has it. The comment says which workflow finished.
- `agent:blocked` with `ready-for-human`: the run did not finish. The comment holds the reason, the agent's outputs and the run ID. On an issue, a draft PR `Timed out:`, `Failed:` or `Cancelled:` can hold the commits.
- A skipped run removes its label and comments why. Skip reasons: results.json in [Live data](#live-data).

## Answer a run

A label starts every run. Comments alone start nothing.

- Reply in an unresolved review thread, so a person writes last, or comment with `/agent <request>`. Then add the trigger label again.
- The worker reacts 🚀 on each `/agent` comment a run handled.
- Once a PR holds an AI review (body starts `# AI review`), the next `review` run works only the answers.

## Change a workflow

- Never edit `.factory/`: the `factory-files` check fails it in CI.
- Patch: `factory/workflows/<name>/<name>.yaml` with the changed fields only. `on: false` turns it off. `factory/workflows/<name>/<name>.md` replaces the task prompt.
- Custom workflow: a folder in `factory/workflows/` with no default: `<name>.yaml` with `description` and `trigger`, `<name>.md` with the task prompt. Other fields start from `DEFAULTS` in `.factory/workflows.mjs`. Folder name kebab-case, not `person`. Then run `node .factory/labels.mjs` to create its trigger label.
- A bad folder name, file or field in `factory/workflows/` makes the worker skip every run of the repo. Its comment names each problem.

## factory.json

`tier` picks the tier patches and GitHub files. `sandbox` sets the hosts the sandbox may reach, a setup command and a Neon branch per run. Fields: `.factory/factory.schema.json`.

## Update .factory/

Each `dot-factory` release opens an issue with `factory:update` in the repo. It starts the `update` workflow: one PR with the new `.factory/`, then `to` hands it to `merge`, which squashes it once `verify` is green. Review it first instead: `to: { merge: null }` in `factory/workflows/update/update.yaml`.

By hand:

```sh
.factory/update          # the newest release
.factory/update <tag>    # one release, such as dot-factory-v1.2.0
```

It copies the release, runs setup and creates missing labels. Commit the diff in a PR.

## Change the factory

Defaults, checks, labels and the worker live in `timschoch/factory`: `dot-factory/` and `systems/worker/`. A change or bug there is an issue or PR in that repo, never a local edit.
