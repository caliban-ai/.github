# Triage guide

How maintainers triage issues and pull requests across the caliban-ai organization. The model is adapted from the [Kubernetes triage process](https://www.kubernetes.dev/docs/guide/issue-triage/).

## The triage state machine

Every new issue is automatically labeled `triage/needs-triage` (by a per-repo GitHub Actions workflow) and added to the [Kanban board](https://github.com/orgs/caliban-ai/projects/1).

A maintainer then moves it out of the needs-triage state with a comment command:

| Command | Effect |
|---|---|
| `/triage accepted` | Removes `triage/needs-triage`, adds `triage/accepted`. Ready to be worked on. |
| `/triage needs-information` | The reporter needs to provide more detail. |
| `/triage duplicate` | Duplicate of another issue. |
| `/triage not-reproducible` | Could not be reproduced. |

Only organization **members** and repository **collaborators** can run these commands (enforced by the workflow via `author_association`).

## Categorizing

When you accept an issue, set:

- **`kind/*`** — the type of work (the issue form usually sets this; correct it if wrong).
- **`priority/*`** — `critical-urgent`, `important-soon`, `important-longterm`, `backlog`, or `awaiting-more-evidence`.
- **`area/*`** — which part of the repo it touches. Area labels are specific to each repo.

## Lifecycle

- `lifecycle/active` — actively being worked on.
- `lifecycle/frozen` — should not be closed for inactivity. We do **not** run stale automation; apply this manually when relevant.

## Curating contributor-friendly issues

Two labels for newcomers, using GitHub's exact names (they power each repo's contribute page):

### `help wanted`
Apply when:
- The task is **clear** and agreed upon — no further design discussion needed.
- The scope is well understood.

### `good first issue`
A strict subset of `help wanted` — apply **both** labels. In addition, a good first issue should have:
- **No barrier to entry** — doable by someone new to the project.
- **Examples** — links to similar past work or PRs.
- **Relevant code identified** — point to the files/functions involved.
- **Ready to test** — existing tests to modify or copy.

Groom these before labeling so a newcomer can succeed without extra back-and-forth.

## Board hygiene

- Closing or merging an item moves it to **Done** automatically.
- Done + closed items are auto-archived after ~2 weeks (configured on the board).
