# Kuvera Project Management

This document describes how the Kuvera project is run on GitHub: the Project board schema, label taxonomy, how sprints work, Definition of Done, and issue template index. It is the authoritative reference for project management conventions.

For sprint goals and the tickets in each sprint, see the [sprint milestones](https://github.com/Jacklevi02/Kuvera-DFIR/milestones) and the per-sprint views on the [Kuvera GitHub Project](https://github.com/users/Jacklevi02/projects/4).  
For coding conventions, see `CLAUDE.md`.  
For how testing works, see [TESTING.md](./TESTING.md).  
For product spec, see `PROJECT.md`.

## Source of truth

- **Live ticket state and status:** the [Kuvera GitHub Project](https://github.com/users/Jacklevi02/projects/4) (Project items are canonical).
- **Sprint goals and sprint membership:** the sprint [milestones](https://github.com/Jacklevi02/Kuvera-DFIR/milestones) (one per sprint, no due date). A ticket is in a sprint when its milestone is that sprint's milestone.
- **Acceptance criteria:** each epic and task issue.
- **Coding conventions, architecture rules:** `CLAUDE.md` in this repo.
- **Definition of Done, project conventions:** this file.

If an issue and its milestone disagree on a sprint goal, the milestone wins.

## Repository

`Jacklevi02/Kuvera-DFIR` — monorepo containing sensor, operator, api, analyzer, console, deploy, and docs.

## Sprints

Sprints are undated. Kuvera is built in spare time, so a sprint is a scope of work, not a block of calendar time.

- A sprint is a milestone plus the tickets in it. It has no start date, end date or due date.
- Sprints run in order. The next sprint starts when the previous one is closed (see [Sprint level](#sprint-level) under Definition of Done).
- Each sprint has its own view on the Project, filtered by its milestone.
- The MVP is Sprint 1 through Sprint 6.
- Do not add due dates to sprint milestones, or date or iteration fields to the Project.

| Sprint   | Milestone                                          |
| -------- | -------------------------------------------------- |
| Sprint 1 | Sprint 1 — Foundations & eBPF hello world          |
| Sprint 2 | Sprint 2 — Sensor as DaemonSet + event pipeline    |
| Sprint 3 | Sprint 3 — Operator skeleton + ForensicCapture CRD |
| Sprint 4 | Sprint 4 — Real capture + chain of custody         |
| Sprint 5 | Sprint 5 — API gateway + analyzer + timeline       |
| Sprint 6 | Sprint 6 — Console + end-to-end MVP                |

## GitHub Project schema

The project uses a single GitHub Project. Sprint membership comes from each issue's milestone, shown in the Project through the built-in Milestone field.

### Custom fields

| Field                    | Type                     | Values                                                        |
| ------------------------ | ------------------------ | ------------------------------------------------------------- |
| Status                   | Single-select (built-in) | Backlog, Todo, In Progress, In Review, Done, Blocked          |
| Milestone                | Built-in                 | One per sprint: Sprint 1 to Sprint 6                          |
| Component                | Single-select            | sensor, operator, api, analyzer, console, deploy, docs, infra |
| Type                     | Single-select            | epic, feature, task, spike, chore, bug                        |
| Estimate                 | Single-select            | 0.5d, 1d, 2d, 3d, 5d                                          |
| Priority                 | Single-select            | P0, P1, P2                                                    |
| Chain-of-custody touched | Boolean                  | true / false                                                  |

### Field usage rules

- **Milestone** is the sprint. There is no Sprint iteration field and no Start or Target date field, because sprints are undated.
- **Component** and **Type** are duplicated as labels on the issue itself. This is intentional: labels are visible everywhere (issue lists, PRs, `gh issue list`); Project fields are only visible inside the Project. Claude Code filters from the CLI using labels.
- **Estimate** uses fixed buckets to avoid spurious precision. If a ticket is bigger than 5d, split it.
- **Chain-of-custody touched** is duplicated as the `chain-of-custody` label and triggers extra review per `CLAUDE.md` rule 4.

### Views

One view per sprint, in sprint order, followed by the cross-sprint views.

| View                   | Layout | Grouping  | Filter                                                           | Sort          |
| ---------------------- | ------ | --------- | ---------------------------------------------------------------- | ------------- |
| Sprint 1               | Board  | Status    | `milestone:"Sprint 1 — Foundations & eBPF hello world"`          | Priority asc  |
| Sprint 2               | Board  | Status    | `milestone:"Sprint 2 — Sensor as DaemonSet + event pipeline"`    | Priority asc  |
| Sprint 3               | Board  | Status    | `milestone:"Sprint 3 — Operator skeleton + ForensicCapture CRD"` | Priority asc  |
| Sprint 4               | Board  | Status    | `milestone:"Sprint 4 — Real capture + chain of custody"`         | Priority asc  |
| Sprint 5               | Board  | Status    | `milestone:"Sprint 5 — API gateway + analyzer + timeline"`       | Priority asc  |
| Sprint 6               | Board  | Status    | `milestone:"Sprint 6 — Console + end-to-end MVP"`                | Priority asc  |
| All Epics              | Table  | Milestone | Type = epic                                                      | Milestone asc |
| By Component           | Board  | Component | `is:open`                                                        | —             |
| Backlog                | Table  | Component | `no:milestone`                                                   | Priority asc  |
| Chain-of-Custody Watch | Table  | Milestone | Chain-of-custody touched = true                                  | Milestone asc |

## Label taxonomy

Labels mirror the Project's `Component` and `Type` fields so they are visible on the issue outside the Project context, and so CLI tools (including Claude Code) can filter without querying the Project API.

### Component labels

| Label                | Colour    | Used for                            |
| -------------------- | --------- | ----------------------------------- |
| `component:sensor`   | `#1d76db` | eBPF DaemonSet work                 |
| `component:operator` | `#0e8a16` | Kubernetes operator and CRDs        |
| `component:api`      | `#5319e7` | gRPC + REST API gateway             |
| `component:analyzer` | `#fbca04` | Python analyzer workers             |
| `component:console`  | `#e99695` | TypeScript + React frontend         |
| `component:deploy`   | `#c5def5` | Helm charts, manifests, dev cluster |
| `component:docs`     | `#bfd4f2` | Markdown docs, ADRs, READMEs        |
| `component:infra`    | `#d4c5f9` | CI, Makefile, tooling, lint config  |

### Type labels

| Label          | Colour    | Used for                                             |
| -------------- | --------- | ---------------------------------------------------- |
| `type:epic`    | `#3e4b9e` | Sprint-sized parent issues with sub-issues           |
| `type:feature` | `#a2eeef` | New user-facing capability                           |
| `type:task`    | `#cccccc` | Default. A concrete unit of work, 0.5d–2d            |
| `type:spike`   | `#f9d0c4` | Timeboxed investigation, output is a written finding |
| `type:chore`   | `#ededed` | Cleanup, refactor, dependency bumps                  |
| `type:bug`     | `#d73a4a` | Something is broken                                  |

### Priority labels

| Label         | Colour    | Meaning                          |
| ------------- | --------- | -------------------------------- |
| `priority:p0` | `#b60205` | Blocks the MVP. Drop everything. |
| `priority:p1` | `#d93f0b` | Blocks the current sprint.       |
| `priority:p2` | `#fbca04` | Should fix when convenient.      |

### Special labels

| Label              | Colour    | Used for                                                                                                       |
| ------------------ | --------- | -------------------------------------------------------------------------------------------------------------- |
| `chain-of-custody` | `#000000` | Touches capture, sealing, hashing, signing, or transparency log. Requires extra review per `CLAUDE.md` rule 4. |
| `good-first-issue` | `#7057ff` | Reserved for post-MVP when the repo opens to contributors.                                                     |

## Issue templates

Templates live in `.github/ISSUE_TEMPLATE/`. Blank issues are disabled to enforce structure.

| Template | File        | Use for                                                                      |
| -------- | ----------- | ---------------------------------------------------------------------------- |
| Epic     | `epic.yml`  | Sprint-sized work with multiple sub-issues. One epic = one sprint goal area. |
| Task     | `task.yml`  | Default. A concrete unit of work, 0.5d–2d, linked to a parent epic.          |
| Spike    | `spike.yml` | Timeboxed investigation. Output is a written finding (comment or ADR).       |
| Bug      | `bug.yml`   | Something is broken.                                                         |

All templates require:

- Acceptance criteria (objectively verifiable).
- Component (mirrors the Project field).
- Chain-of-custody flag (mirrors the Project field).

Tasks additionally require a parent epic and an estimate. Epics additionally require a sprint assignment.

## Definition of Done

### Ticket level

A ticket can move to `Done` when:

1. Acceptance criteria are all met.
2. Tests added or updated (where applicable; spikes are exempt).
3. `make lint` passes.
4. `make test` passes.
5. Code reviewed (self-review acceptable while solo; required PR review once team grows).
6. Merged to `dev` via PR (no direct commits to `dev` or `main`).
7. If `chain-of-custody` labelled: change explicitly called out in the PR description and reviewed against `CLAUDE.md` rule 4.

### Sprint level

A sprint is closed when:

1. All tickets in the sprint are either `Done` or explicitly moved to a later sprint with a written reason.
2. `make lint` and `make test` pass on `dev`.
3. `docs/sprint-demos/sprint-N.md` is written, containing:
   - **What was built** — short prose summary.
   - **What works end-to-end** — bullet list of demoable flows, or "infrastructure-only sprint, no user-visible output" if applicable.
   - **What was punted** — tickets moved to a later sprint and why.
   - **Screencast or terminal recording** — link, where it makes sense.
4. The next sprint's view is checked for tickets that depend on anything punted from this sprint.
5. Any new `chain-of-custody`-labelled tickets are reviewed against `CLAUDE.md` rule 4.

## Workflow conventions

1. No commits to `main` or `dev` directly. Feature branches and PRs only.
2. Branch naming: `<issue-number>-<ticket-id>-<component>-<slug>` — e.g. `4-t11-infra-scaffold-monorepo-directory-structure`, `10-t17-infra-github-actions-ci-lint-test-on-every-pr`. This mirrors the GitHub default branch name created from an issue and keeps branches sortable by issue number.
3. PR descriptions reference the issue: `Closes #42`.
4. Chain-of-custody-touching PRs must state so explicitly in the description.
5. DCO sign-off required on every commit. No CLA.
6. Tickets stay in `In Progress` for at most one sprint. If a ticket spans sprints, it gets split.

## Roles (for when the team grows)

While solo, all roles are the maintainer. Documenting now for forward compatibility:

- **Maintainer:** approves PRs, owns the Project, owns the roadmap.
- **Reviewer:** any contributor with merge rights, required for non-trivial PRs.
- **Chain-of-custody reviewer:** the maintainer for now; will be a named role with separate sign-off once the team grows beyond one.

## Tooling assumptions

- `gh` CLI for issue and Project manipulation.
- `make` targets defined in `CLAUDE.md`: `dev-cluster`, `build`, `deploy-dev`, `test`, `lint`, `e2e`.
