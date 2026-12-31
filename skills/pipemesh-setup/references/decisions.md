# Choosing the shape: pipeline, workflow, or both — and each job's job_type

Pipemesh has two workloads, and most repositories want both. Picking
the wrong one is the most expensive mistake in a migration, so make
this decision deliberately and ask when the evidence is mixed. Then
every job gets a `job_type:` (see *Choosing each job's job_type*
below). A body's `type:` follows from the decision: `type: pipeline`
for the pipeline's body (and the bodies `job_type: pipeline` jobs run),
`type: workflow` for every workflow's.

## The two workloads

**Pipeline** — long-lived. Every commit on the repository's default
branch becomes a *revision* that promotes job by job through the stages.
Each job remembers which revision it last ran, so the board answers
"what is in staging right now". A newer revision supersedes older ones
queued behind a slow or failed job. Rollback, promotion holds and DORA
metrics live here. One pipeline per repository, registered as
`pipeline`. A pipeline takes no triggers: the default branch *is* its
trigger.

**Workflow** — one-shot. A trigger (pull request, tag, push, schedule,
manual click, or a pipeline job delegating to it) starts a *run* of the
whole DAG, which settles with one verdict. The run is the record. Any
number of workflows per repository.

## Mapping what the repo does today

| What the existing CI does | Workload | Trigger |
| --- | --- | --- |
| Deploys a service/app to environments on merge to the default branch | pipeline | (default branch) |
| Build + test on every push to the default branch, feeding a deploy | pipeline (the `build` stage) | (default branch) |
| Build + test on the default branch with **no** deploy anywhere | ask — see below | |
| Lint/test/build on pull requests | workflow | `on: pull_request` |
| Lint/test on pushes to any branch (not just PRs) | workflow `on: pull_request` — feature-branch pushes without a PR don't run | |
| Publishes a library, CLI, SDK, chart or image on a tag | workflow | `on: tag`, with `tags:` listing `"v*"` |
| Nightly / scheduled jobs (sweeps, base-image refresh, cleanup) | workflow | `on: schedule`, quoted `cron:` |
| `workflow_dispatch` / "Run pipeline" buttons with inputs | workflow, no triggers (manual-only), `inputs:` | |
| Deploys from a non-default branch (`release/*`, `prod`) | ask — Pipemesh watches one branch per repository, the one it was added with (by name, its default branch). Options: release by tag (`on: tag`), a manual workflow with an input naming what to deploy, or fold that branch's flow into the main pipeline | |
| Preview environments per PR | workflow `on: pull_request`; the preview deploy is a `job_type: task` there (a deploy is pipeline-only) | |
| A heavy CI suite that must pass before deploy | a `job_type: workflow` job in the pipeline running the suite's `type: workflow` body (one node, one verdict) | |

Rules of thumb:

- **Side effects on long-lived environments → pipeline.** Deploys,
  migrations, infrastructure applies. That is where supersede,
  "skip unless something changed", rollback and holds pay off.
- **An immutable record of one event → workflow.** A release of
  version 1.4.2 must be reproducible as "that run", not "whatever the
  pipeline was at".
- **PR checks are always a workflow.** The same `type: workflow` body
  can serve both a PR workflow and the pipeline's build stage
  (`!include` it twice: under `pipemesh.workflows` and as the `body:`
  of a `job_type: workflow` job in the pipeline).
- **A library that publishes on merge to main** (continuous release,
  no tags) is a judgment call: a pipeline gives "what version is
  published right now" and skips publishes when nothing changed; a
  workflow `on: push` gives one record per publish. Ask.

## When to ask (and what)

Ask only when the answer changes the file you write. Batch the
questions (at most four at once — pick the ones that matter most), offer concrete options, and lead with
your recommendation and the evidence for it. Good triggers for a
question:

1. **Default-branch CI with no deploy.** "Your main-branch CI builds and
   tests but deploys nothing. Should it be a pipeline (a live board of
   main, with build reuse) or just PR checks plus a push workflow?"
   Recommend the pipeline when there is any artifact (image, bundle,
   package) that something downstream will eventually ship.
2. **Where the work runs.** When existing GitHub Actions workflows lean
   on marketplace actions that have no shell equivalent, use
   proprietary runners, or the team wants a small first step: offer
   *port to Pipemesh jobs* (hosted runners, full artifact/caching model)
   versus *keep the Actions workflows and let Pipemesh orchestrate them*
   (`github_actions: <file>` on the job, minimal change, Actions stays
   the compute; the job keeps its job type — a deploy on Actions is a
   `job_type: deploy`). Mixed is fine: port the build, run the deploy on
   Actions.
3. **Environments and order.** If the deploy targets are ambiguous
   (several environment names, a matrix of regions, conditions on
   branch names), confirm the promotion order: e.g. staging → production,
   or per-region lanes.
4. **Approvals.** If production is gated today (GitHub environment with
   required reviewers, `when: manual`, Jenkins `input`), tell the user
   how Pipemesh holds promotions (see `onboarding.md` → Holding
   production) and confirm that is acceptable before dropping the gate
   from the config.
5. **Monorepo granularity.** Several deployable services in one repo:
   one pipeline with path-filtered jobs, or a dispatch pipeline with a
   child pipeline per service (each with its own board)? Recommend the
   child pipelines when services deploy independently and there are
   more than two or three of them.
6. **Image architecture.** A job builds for its runner's architecture: on
   pipemesh.io amd64, unless it names a `linux-arm64-*` runner. When the
   repository builds container images or native binaries that run on
   arm64 machines (Graviton nodes, arm64 Lambda), ask how to build them
   — on an arm64 runner, cross-compile, emulate with QEMU, or deploy
   amd64 (artifacts-and-caching.md → Images) — instead of silently
   producing amd64 artifacts.
7. **What happens to the old CI.** Keep it running side by side for a
   while (safest; recommended), convert Actions workflows to be
   dispatched by Pipemesh, or remove them in the same PR.

Do not ask about things you can read from the repository (language,
package manager, test command, lockfile, Dockerfile location, branch
names) or things with a conventional default (stage names, job names,
cache keys). Make the call and say what you chose in the summary.

When the harness has a structured question tool (Claude Code's
`AskUserQuestion`), use it; otherwise ask in plain text with numbered
options and say which one you would pick. If the user is not available
to answer (a non-interactive run), take the recommended option and list
the assumption at the top of the summary.

## Monorepos and several repositories

- **Single deployable, many packages** (a web app plus internal libs):
  one pipeline; `checkout:` on each job lists the directories it reads
  (and the root files its tools read), so a change to one package
  re-runs only the jobs that read it.
- **Several services, one build tool that knows the graph** (Nx,
  Turborepo, Bazel): a dispatch pipeline. A `graph` job (a `build`
  that checks out the whole tree) uses the build tool's fingerprint
  component (`nx/fingerprint@1`, `turbo/fingerprint@1`,
  `bazel/fingerprint@1`) and produces one artifact per service; one
  `job_type: pipeline` job per service runs a shared `type: pipeline`
  service body and passes it `with: { service: <name> }`. The body's
  build consumes its service's artifact
  (`INPUTS: ../graph/${{ params.service }}`) and names it in
  `checkout_fingerprint: !env INPUTS`: it checks out the whole tree, and
  the service receives a revision only when that artifact, or something
  else its jobs read, changed. See `patterns.md`.
- **Several services, no build graph** (plain directories): the same
  dispatch shape without the graph job. The body's build lists the
  directories it reads (`checkout: [services/${{ params.service }},
  libs/shared]`), and those decide which services receive a revision. A
  build with `checkout: true` and no `checkout_fingerprint:` brings its
  service every revision.
- **The service is spread over several repositories** (client library
  in one, consumer in another): one pipeline declaring `repos:`; jobs
  pick their repository with `repo:`. Every declared repository must be
  reachable by the same Pipemesh organization's connection.

## Choosing each job's job_type

`job_type:` says what a job is (`type:` is a structure's shape — on a
job it is always `job`). Every job has one: a job without it is a load
error, and nothing defaults to `task`. The job type decides when the
job runs, what it checks out by default, and where it may appear;
`skip:` is deprecated and ignored (`npx pipemesh check` warns), so
never write it. Decide it from what the
job's commands do, not from its name:

| What the job does | `job_type:` | when it runs | `checkout:` | where |
| --- | --- | --- | --- | --- |
| compiles, tests, lints, type-checks, builds an image or bundle, computes build-graph fingerprints — reads the source and is hermetic | `build` | reuses an earlier pass with the same fingerprint (*reused*), else runs | `true` by default | pipelines, workflows |
| signs, packages, converts or scans what it consumes, reading no source | `build` with `checkout: false` | reuses an earlier pass with the same fingerprint (*reused*), else runs | `false` | pipelines, workflows |
| ships to an environment or to users: deploy what it consumes, migrate, apply infrastructure, release a package from the pipeline | `deploy` | skips when its fingerprint matches its last success (*no changes*); after a failed or cancelled run, runs in full until one succeeds | `false` by default | **pipelines only** |
| tests several deploys together (end-to-end), or one deploy for too long to hold it | `test` that `needs:` them | reuses an earlier pass, but runs again when a job it `needs:` has run | `false` by default | pipelines, workflows |
| anything that must run every time: notifications, checks that read pull-request context (commit-message lint), a PR preview deploy, a tag release in a workflow | `task` | every time | `false` by default | pipelines, workflows |
| runs a body (a CI suite, the PR checks) as one node and waits for its verdict | `workflow` | every time; each build in its body reuses an earlier pass with the same fingerprint and hands up that pass's artifacts | not allowed | pipelines, workflows |
| hands the revision to a child pipeline (one per service in a monorepo) | `pipeline` | when something its child's jobs read changed | not allowed (its child's jobs say what they read) | **pipelines only** |

A build's or deploy's fingerprint covers the job's definition, the
files it checks out, the digests of what it consumes, its parameters
and the versions of the secrets and config it declares. A pipeline
job's fingerprint is what its child's jobs read from outside the child
(the files they check out, `../` artifacts, exports, images, Settings
variables and secrets), plus its body's text, its `with:` and its `env:`.

Judgment calls:

- **A smoke test of one deploy is a validation, not a job**: write it
  under the deploy's `validations:` (definition.md → *Validations*). It
  runs each time the deploy ships something, and holds newer revisions
  and later jobs until it finishes. A separate job after the deploy
  doesn't hold it, so it could test a newer revision than its own.
- **Tests are builds** when they depend only on the files they check
  out (unit, integration against services started in the script). A
  test of what a deploy put live is a validation or a `test` (above);
  one that reads anything else outside the repository and its consumes
  — a third party's endpoint, the date — is a `task`.
- **A test of an artifact** (it consumes the bundle and checks out
  nothing) is a `build` with `checkout: false`: a bundle it already
  tested reuses that run.
- **Building and pushing an image** that a later deploy ships by
  digest is a `build` (it's an output, like a bundle). **Releasing to
  users** from the pipeline — `npm publish`, a PyPI upload, a
  component or chart release — is a `deploy` (it runs when what it
  ships changed). The same release in a tag workflow is a `task` (a
  workflow has no deploys).
- **A build that reads only part of the tree** keeps `job_type: build` and
  narrows `checkout:`, coarsely: its directories (a service and the
  libraries it uses), or `"**"` minus what it doesn't read (`"!docs"`,
  `"!**/*.md"`; git's reading, definition.md). A wrong narrowing fails the job on the missing file;
  a list of loose files is the easiest way to get one wrong.
- **A deploy reads its scripts, not the source**: its `checkout:`
  lists `deploy` (or `charts/app` and `scripts/deploy.sh`), plus
  `consumes:` for what it ships. A deploy that checks out the whole
  repository redeploys on every commit.
- **Nothing overrides the job type** (`skip:` is ignored). A costly check
  whose inputs are all checked out is a `build`, so it reuses; a job
  that must run every time is a `task`.
- **A build or deploy that reads nothing** (no checkout, no consumes,
  no secrets or `vars:`, no consumed image, no `repos:`) runs once and
  then is reused or shows *no changes* forever: list what it reads in
  `checkout:`, or make it a `job_type: task`. `npx pipemesh check`
  warns.
