# Contributing to caliban-ai

Thanks for contributing! This guide applies to every repository in the caliban-ai organization (`caliban`, `prospero`, `gonzalo`, and others).

## Filing issues

Use the issue forms when you open a new issue:

- **Bug report** — something is broken.
- **Feature request** — a new capability or enhancement.
- **Support / question** — how to use the project.

Keep one concern per issue. Blank issues are disabled so the right template is always used.

Every new issue is automatically labeled `triage/needs-triage` and added to the [Kanban board](https://github.com/orgs/caliban-ai/projects/1). A maintainer will triage it.

## How work flows

1. **Opened** → auto-labeled `triage/needs-triage`, lands in the board's Backlog.
2. **Triaged** → a maintainer runs `/triage accepted` (or asks for more info). See [TRIAGE.md](TRIAGE.md).
3. **In progress** → someone picks it up; board status moves through In progress / In review.
4. **Closed / merged** → the board automatically moves it to Done.

## Labels

We use a Kubernetes-style label taxonomy:

- `kind/*` — what it is: `bug`, `feature`, `documentation`, `cleanup`, `flake`, `support`, `design`, `epic`.
- `priority/*` — urgency: `critical-urgent`, `important-soon`, `important-longterm`, `backlog`, `awaiting-more-evidence`.
- `triage/*` — triage state: `needs-triage`, `accepted`, `needs-information`, `duplicate`, `not-reproducible`.
- `lifecycle/*` — `active`, `stale`, `frozen`.
- `area/*` — which part of the codebase (specific to each repo).
- `good first issue` / `help wanted` — curated for newcomers and contributors.

You don't need to pick labels — maintainers assign them at triage. You're welcome to suggest a `kind/*`.

## Picking up work

Look for [`help wanted`](https://github.com/search?q=org%3Acaliban-ai+label%3A%22help+wanted%22+state%3Aopen&type=issues) and [`good first issue`](https://github.com/search?q=org%3Acaliban-ai+label%3A%22good+first+issue%22+state%3Aopen&type=issues) across the org. Comment to claim an issue before starting significant work.

## Pull requests

1. Branch from the default branch.
2. Link the issue your PR addresses (`Closes #123`).
3. Keep PRs focused — one logical change.
4. Fill in the PR checklist (kind label, tests, docs).
5. A maintainer reviews and merges.

See [TRIAGE.md](TRIAGE.md) for how maintainers triage and label.
