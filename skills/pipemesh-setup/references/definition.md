# The definition: pipemesh.yaml

Condensed from pipemesh.io/docs/definition and /docs/release-flow.
When something here and the live docs disagree, the docs win.

Contents: file layout · types · registration · triggers & inputs ·
bodies · job keys · job types · checkout · when a job runs · executors ·
job_type: workflow and job_type: pipeline · ordering · matrix ·
components · other repositories · renaming jobs · removed keys ·
editor validation

Every example here is block style, and so is every file you write:
one `- item` per line for a list, one `key: value` per line for a map,
never `[a, b]` or `{ a: b }` (an empty `[]` or `{}` is the one
exception). Inline YAML quoted in a sentence or a table below is
shorthand only.

## File layout

`pipemesh.yaml` at the repository root is the single entry point. One
root key is Pipemesh's: `pipemesh:`, which registers workloads. Every
other root key is yours (a body, a job, a map of helpers, an included
file) and must be **reached** from `pipemesh:` through `!ref` —
directly or via other definitions. An unreached key is a load error
(that is how typos are caught).

```yaml
# yaml-language-server: $schema=https://pipemesh.io/api/meta/pipemesh-definition.schema.json
build_body: !include .pipemesh/build.yaml        # a file brought in whole (it says type: workflow)

pipeline:                                         # your definition: a body
  type: pipeline                                  # it stands alone, so it says its shape
  stages:
    - build
    - staging
  jobs:
    build:
      job_type: workflow                          # runs build_body as one node
      stage: build
      body: !ref build_body
    deploy_staging:
      job_type: deploy                            # checks out nothing by default…
      production: false
      stage: staging
      consumes:
        DIST: build/compile/dist                  # …ships what the build produced
      checkout:
        - deploy                                  # …with the scripts it runs
      script: ./deploy/run.sh staging

pipemesh:
  pipelines:
    pipeline: !ref pipeline
  workflows:
    checks:
      body: !ref build_body
      on: pull_request
```

- `!include <path>`: a `.yaml`/`.yml` file, path from the repository
  root, read at the same commit; used whole (no merging). Included files
  may include others; they may not contain `pipemesh:`.
- `!ref <a.b.c>`: the value at that key path, from the root **of the
  file the tag is written in** (never across files). A whole value only
  — never part of a string, never merged with sibling keys. A `!ref`
  list item whose value is a list splices its items in.
- `vars: [NAME, …]` on a job: the job gets the value set in the
  repository's Settings (or its organization's) under each name
  (`UPPER_SNAKE_CASE`), shaped like `secrets:`. A name has one source:
  a `vars:` name the body's `env:` or the run that started the job also
  sets is a load error. The old `NAME: !settings` under `variables:` is
  a load error that says so. Settings belong to the revision:
  each revision pins the versions current when it started, and an edit
  (`npx pipemesh vars set NAME …`) starts a revision of the repository's
  pipeline when one of its jobs reads it. A child pipeline's job that
  reads it gets the edit through the parent: the parent's revision
  starts, and its `job_type: pipeline` job hands it over.
- `image: !env NAME`: the job's image is the value of its variable
  `NAME` — a `vars:` one holding a full image reference, best pinned
  by digest, an `env:` value (resolved when the definition loads), or
  an `oci` entry the job consumes as `NAME` (the image another job
  built, pinned by digest). Only `image:` takes it, and a `uses:` job
  passes it as `with: { image: !env NAME }`; secrets never can. `!var`
  is the old spelling and a load error. With `vars:`,
  changing the variable starts a revision that runs in the new image,
  and a rollback restores the old one; a name that isn't set, or a
  value that isn't an image reference, stops the revision (the
  definition doesn't load), so set the variable before the definition
  that names it lands. `npx pipemesh check` can't read Settings and
  checks the name only.
- YAML anchors, aliases and merge keys (`&x`, `*x`, `<<:`) are load
  errors. `!ref` is the one way to reuse a value.
- Larger repos: keep `pipemesh.yaml` short and put bodies in
  `.pipemesh/<name>.yaml` (and components in `.pipemesh/components/`).
  Pipemesh reads these files itself; jobs don't need them checked out.

## Types: what shape a structure has

`type:` names a structure's shape: `job`, `workflow`, `pipeline` or
`component`. (What a *job* is — build, deploy, … — is its `job_type:`,
a different key; see Job types.)

- **Required where a structure stands alone**: a root definition in
  `pipemesh.yaml` that is a body or a job, any other `!ref` target used
  as one, every file reached with `!include` that is a body or a job,
  and every component. A standalone structure without `type:` is a load
  error naming its shape.
- **Optional where the position fixes the shape** — a job written
  inline under `jobs:`, a body written inline under `body:`, an inline
  registration entry — and checked when given.
- **Plain data has none**: a cache definition, a list of script lines,
  a map of helper values reached with `!ref` or `!include`.

It is checked where the structure is used:

| used as | must be |
| --- | --- |
| an entry of `jobs:` | `type: job` |
| `pipemesh.pipelines.<name>` (or its `body:`) | `type: pipeline` |
| `pipemesh.workflows.<name>` (or its `body:`) | `type: workflow` |
| `body:` of a `job_type: workflow` job | `type: workflow` |
| `body:` of a `job_type: pipeline` job | `type: pipeline` |
| `uses:` / a `setup:` step's `uses:` | `type: component` |

A mismatch is a load error naming both sides — "job `orders` is
`job_type: workflow`, so its body must be `type: workflow`;
`.pipemesh/service.yaml` is `type: pipeline` — to hand revisions to it,
write `job_type: pipeline`". One `type: workflow` body can back a
workflow registration and any number of `job_type: workflow` jobs; a
`type: pipeline` body backs the pipeline or `job_type: pipeline` jobs.
No body is both.

```yaml
# .pipemesh/lint.yaml — a job kept in its own file
type: job
job_type: build
stage: verify
checkout:
  - src
script: make lint
```

```yaml
# pipemesh.yaml — using it
lint: !include .pipemesh/lint.yaml
pipeline:
  type: pipeline
  stages:
    - verify
  jobs:
    lint: !ref lint
pipemesh:
  pipelines:
    pipeline: !ref pipeline
```

## Registration

```yaml
pipemesh:
  pipelines:
    pipeline: !ref pipeline            # a type: pipeline body (!ref, !include or inline), or body: under the entry
  workflows:
    checks:
      body: !include .pipemesh/ci.yaml # a type: workflow body
      on: pull_request
    release:
      body: !include .pipemesh/release.yaml
      on: tag
      tags:
        - "v*"
    smoke:
      body: !include .pipemesh/smoke.yaml   # no trigger = manual-only
```

`pipemesh:` holds `pipelines:` and `workflows:`; the section says what
a registration is, and the body's `type:` must agree with it. Triggers
(`on:`, `cron:`, `tags:`, `targets:`, `inputs:`) sit on the
registration entry, never in a body, so one body serves a registration
and a delegating job alike. `type:` belongs to the body, not to an
entry that has `body:`; an entry written inline (its own `stages:` and
`jobs:`) may carry it.

- **One pipeline per repository**, named `pipeline` (its URL is
  `/github.com/<org>/<repo>/-/pipeline`). It takes no triggers: every
  commit on the repository's branch — the one it was added with, by
  name — is a revision.
- Any number of workflows. Names match `[a-z0-9][a-z0-9_-]*`, unique
  across both sections; `settings`, `jobs`, `runs`, `events`,
  `workflows`, `pipelines`, `repository`, `default` are reserved, and a
  workflow may not be called `pipeline`.
- A declared workload is live from the moment it is named: URL,
  history, run counter.

## Triggers & inputs (workflows only)

| `on:` | filter | meaning |
| --- | --- | --- |
| `push` | — | a new head on the **repository's branch** (runs beside the pipeline's revision) |
| `pull_request` | `targets:` — a list of exact branch names (`main`) | each PR head, and merge-queue groups |
| `tag` | `tags:` — a list of `*`/`?` globs (`"v*"`) | a pushed tag |
| `schedule` | `cron: "0 3 * * *"` | UTC; always quote the cron |
| `manual` | — | explicit manual trigger (no `on:` at all is also manual-only) |

Pushes to other branches never start runs, so a `branches:` filter can
only repeat the repository's branch — any other name never fires. Leave
it out. A tag
trigger fires for tags pushed after it is registered (existing tags are
history). `on:` (one trigger) and `triggers:` (a named map of several)
are mutually exclusive. Several triggers on one entry share one history:

```yaml
release:
  body: !include .pipemesh/release.yaml
  inputs:
    channel:
      default: stable
      description: Release channel
  triggers:
    stable:
      on: tag
      tags:
        - "v*"
    nightly:
      on: schedule
      cron: "0 3 * * *"
      inputs:
        channel: nightly
```

`inputs:` declares names and defaults; triggers supply values; an
undeclared input is a load error; an input without a default needs a
value on every trigger. Values arrive in the run as variables.

## Bodies

A body is `type:` (`workflow` or `pipeline`; required when the body
stands alone), `stages:` (a list, required), `jobs:` (a map, required),
optional `env:` (body-wide), optional `params:` (what the job that runs
the body passes with `with:`), and for pipelines optional `repos:`.
Nothing else — no `kind:`, no triggers. A `type: workflow` body can
back a workflow entry and `job_type: workflow` jobs at once; a
`type: pipeline` body backs the pipeline or `job_type: pipeline` jobs.

## Job keys

| key | what it does |
| --- | --- |
| `type` | the shape, `job`: required when the job stands alone (its own file, a root key reached with `!ref`, or a job a `!ref` picks out of another definition, like `!ref ci.jobs.lint`), optional inline under `jobs:` |
| `job_type` | **required**: what the job is — `build`, `test`, `deploy`, `task`, `workflow`, `pipeline`. Decides when the job runs, its `checkout:` default and where it may appear. A job without it is a load error naming the first untyped job |
| `production` | **required on a `job_type: deploy`**, refused elsewhere: `true` when the deploy reaches production (what DORA, `pipemesh deployments` and `pipemesh deployed` count), `false` for staging, preview, canary. A matrix's variants share it; it changes nothing about how the job runs |
| `validations` | on a `job_type: deploy` only: the checks of what it deployed, a map of names; the deploy isn't done until they finish (*Validations*, below) |
| `stage` | **required**; must be one of the body's `stages`. Places the job on the board — does **not** order execution |
| `checkout` | the repository files the job's work reads, and all its workspace holds: `true`, `false` or a list of paths. Default from the job type |
| `checkout_fingerprint` | `!env NAME`, a file the job consumes: its digest says whether the checkout changed, in place of the files' own hash (checkout, below). On `build`, `test`, `deploy` and `task` jobs that check something out |
| `reuse` | `job_type: build` only: `trusted` reuses only passes a trusted run made (never a pull request's own) |
| `script` | shell, as a block scalar (`|`) or a list of lines; runs in `bash`. A block scalar reaches the job verbatim: blank lines and trailing spaces are kept, so a heredoc writes exactly what it says |
| `before_script` / `after_script` | joined with `script` into one shell script under `set -e`: `after_script` does **not** run when `script` fails |
| `uses` / `with` | run a component instead of a script; on `job_type: workflow`/`pipeline`, `with` alone passes the body's `params:` |
| `github_actions` | run the job as a GitHub Actions workflow and wait for it: the file (`deploy.yml`), or a map of `workflow`, `ref`, `inputs` |
| `setup` | a list of steps, each `uses:` (and `with:`): script-only components prepended to `script` |
| `body` | `job_type: workflow` and `job_type: pipeline` only: the body to run (`!ref`, `!include`, inline; its `type:` matches the job type) |
| `image` | a **public** container image with bash, git, curl and tar (private images: build them with an `oci` entry's `build:` and consume them), or `!env NAME`: the image a job variable holds: a `vars:` name pins it in Settings, a consumed `oci` entry runs in what another job built |
| `services` | loads but is **ignored** by the runners — start services in the script (patterns.md §12) |
| `env` | the job's environment variables, as literal strings; on `job_type: workflow`/`pipeline`, the child's |
| `vars` | names read from the repository's Settings variables (`UPPER_SNAKE_CASE`), like `secrets:`; one source per name across `env`, `vars`, `secrets`, `consumes` and `id_tokens` |
| `secrets` | names of repository secrets the job receives (it gets no others) |
| `id_tokens` | OIDC tokens the job gets as masked variables, as GitLab CI declares them: a map `NAME: { aud: <audience> }` (`aud` may be a list). Minted when the job starts; `UPPER_SNAKE_CASE`, never `CI_` or `PIPEMESH_`, one source per name, at most 10 |
| `needs` | jobs to wait for; no files flow along it (a job reads what it `consumes:`) |
| `consumes` | entries to receive, a map `NAME: <job>/<key>`: `$NAME` is a file entry's path in the workspace or an image's `ref@digest`; also an ordering edge and a fingerprint input |
| `produces` | entries this job outputs (files, images): a path, `oci`, or `{ type, path, expire, when, build, verify }`. An `oci` entry (`type: oci`) with `build: <dir>` (or `{context, dockerfile, args}`) is an image Pipemesh builds and keeps; one without `build:` the script pushes to `$(pipemesh place <key>)` after `pipemesh login`, or records with `pipemesh produce`, and `verify:` (bash) replaces the check of an image it records — see artifacts-and-caching.md → Images |
| `reports` | what the job writes for people to read, shown in the job's Reports tab: `key: <path>` or `key: { path, title, expire }`. A directory with `index.html` is a site, a `.md` file a document, an image an image. Uploaded whatever the outcome; a missing one never fails the job. Not consumable and not in the fingerprint: an output a job also reads goes under `produces:` too. On `github_actions:` jobs a key is the run's Actions artifact of that name. Not on `job_type: workflow`/`pipeline` (their body's jobs declare them). Reports count toward the organization's artifact storage and expire as artifacts do unless `expire:` says otherwise; a site holds at most 10,000 files |
| `cache` | `key`, `restore_keys`, `paths`, `policy` — see artifacts-and-caching.md |
| `runner` | where it runs: a runner the instance offers, or the organization's own, by name (see *Runners* below). Absent: the instance's Default runner |
| `matrix` | load-time expansion |
| `timeout_seconds` | integer; default 3600 on Pipemesh runners, and at most the runner's own limit when it has one |
| `retry` | re-attempts a failed job in a workflow run |
| `allow_failure` | `true`: a failure doesn't block what follows (the job publishes nothing) |
| `repo`, `repos` | work in / mount another declared repository |
| `was` | take over a renamed job's history |

Unknown keys are load errors (closed schema). Job names are lowercase
letters, digits, `_` and `-`. Keys from other CI systems that **do not
exist**: `when`, `only`, `except`, `rules`, `extends`, `dependencies`,
`environment`, `if`, `runs-on`, `steps`, `env`, `strategy`,
`continue-on-error` — see the migration references for what replaces
each. Keys Pipemesh **removed**: `kind:` (now `job_type:`), `paths:`,
`delegate:`, `trigger:`, `workload:`, `artifacts:`, `publish:`,
`tags:`, `rules:`, `config:` (see the end of this file).

## Job types

Every job has a job type; write `job_type:` on every job. Nothing
defaults: a job without `job_type:` is a load error naming the first
untyped job. The job type decides when the job runs; `skip:` is
deprecated and ignored (When a job runs, below).

| `job_type:` | when it runs | `checkout:` | allowed in | runs |
| --- | --- | --- | --- | --- |
| `build` | reuses an earlier pass with the same fingerprint (*reused*), else runs | `true` by default | pipelines, workflows | an executor |
| `deploy` | skips when its fingerprint matches its last success (*no changes*); after a failed or cancelled run, runs in full until one succeeds | `false` by default | **pipelines** | an executor |
| `test` | reuses an earlier pass of the same inputs, against the same runs of the jobs it `needs:`, else runs | `false` by default | pipelines, workflows | an executor |
| `task` | every time | `false` by default | pipelines, workflows | an executor |
| `workflow` | every time; the builds in its body reuse what they can | not allowed | pipelines, workflows | a `type: workflow` body, waited for |
| `pipeline` | when something its child's jobs read changed | not allowed (its child's jobs say what they read) | **pipelines** | a child pipeline (a `type: pipeline` body), handed the revision |

- **`build`** reads the source and is hermetic, so an earlier pass with
  the same fingerprint can stand in for it. Tests, lint, image builds
  and build-graph fingerprint jobs (`nx/fingerprint@1`, …) are builds;
  so is a job that signs or packages what it consumes, with
  `checkout: false`. `reuse: trusted` limits it to passes a trusted run
  made.
- **`deploy`** ships what it consumes to an environment and runs when
  that changed since its last success. Pipelines only: the last
  success it compares with, the revision each environment runs,
  rollback and holds exist only in a pipeline. A pull-request preview
  or a manual hotfix deploy is a `task` in a workflow. Every deploy
  says `production: true` or `production: false`.
- **`test`** is for a suite over several deploys, or one too slow to
  hold a deploy. It is reused like a build, but runs again when a job it
  `needs:` has run. It doesn't keep the next revision out, so a smoke
  test of one deploy goes under that deploy's `validations:` instead. It
  takes no `produces:` (`reports:` stays), and must read something or
  need a job. Unit tests and lint stay a `build`: the behavior is the same.
- **`task`** is anything else; it runs every time a revision or run
  reaches it (notifications, checks that read pull-request
  context such as the commit message). A job that must run every time
  is a task.
- The checkout default can be overridden on the job (a `job_type: build`
  whose `checkout:` lists `services/orders` and `libs`); when the job
  runs cannot. The board's Rules tab shows each effective value
  and where it came from: "checkout: true (from job_type: build)". For a
  `job_type: workflow`/`pipeline` job it also shows an `artifacts:` row
  (what its body reaches with `../`) and, for a pipeline job, what each
  of its child's jobs reads. It warns when a run succeeded
  without writing a report the job declares (its output path likely
  moved).
  `npx pipemesh check` lists the effective values.
- `job_type:` belongs to the job, never to a component: the same
  component can be a build in one definition and a task in another.

Decision guide: decisions.md → *Choosing each job's job_type*.

## checkout: what a job reads

```yaml
checkout: true            # the whole repository
```

```yaml
checkout: false           # nothing
```

```yaml
checkout:                 # exactly these
  - services/orders
  - libs/money
  - package.json
```

```yaml
checkout:                 # everything but these
  - "**"
  - "!docs"
  - "!**/*.md"
```

- A path is itself and everything under it; globs cut finer
  (`apps/*/package.json`, `"**/Dockerfile"`). All paths are anchored at
  the repository root (for a job with `repo:`, that repository's root).
  Quote an entry that starts with `*` (`"**/Dockerfile"`); others,
  `${{ … }}` included, need no quotes in a block list.
- **It is enforced.** On the instance's runners and on your own the
  job's workspace holds exactly what it checks out (a
  sparse checkout), plus what it consumes. A file the list leaves out
  isn't there, and a script that reads it fails. So keep it coarse:
  whole directories, and for "everything but", `"**"` with exclusions,
  never a long list of root files that goes stale. A build narrowed to
  directories still needs the root files its tools read (`package.json`,
  lockfiles, `tsconfig.json`, `.nvmrc`, `gradlew` + `gradle/`,
  `Makefile`, tool pins); `"**"` minus what it doesn't read keeps them.
  A deploy lists the directory of scripts and charts it runs.
- **Exclusions**: an entry starting with `!` excludes, and the list is
  read as git reads a sparse checkout: each file follows the most specific
  path an entry matches (the file, then its directory, then the one
  above), and among entries on the same path, the last one. So
  `["**", "!docs"]` is everything but `docs/`, `["**", "!docs",
  "docs/api"]` keeps `docs/api`, and `["**", "!**/*.md"]` drops every
  Markdown file. `"**"` stands in a list only beside an exclusion; a list
  of exclusions alone is a load error. Quote them in YAML (`- "!docs"`):
  a bare `!` starts a tag.
- **No `.git` in a build or deploy**: Pipemesh fetches the commit one
  deep, with only the checked-out files' contents, and leaves the job its
  files: no repository, history or remote. A job that runs git
  (`git describe`, `git ls-files`, a script that checks the tree) is a
  task, or takes what it needs as a declared input.
- **A task keeps its repository**: `origin` holds the repository's token,
  one commit deep on runners (the whole history on CodeBuild), even with
  `checkout: false`. A task that needs history fetches it itself:
  `git fetch --filter=blob:none --unshallow origin
  "+refs/heads/$t:refs/remotes/origin/$t"` (history without file
  contents, a few MB), then `git merge-base`.
- **It is the job's fingerprint input**: a build or deploy runs again
  only when a file it checks out changed (or a consumed digest, its
  definition, a secret or config version). A `true` checkout makes
  every commit new work for the job. A task runs every time anyway.
- **Added for you** (to the workspace and the fingerprint): each file
  named by `${checksum:<file>}` in the job's cache key, and each
  `build:` context and Dockerfile of a `produces:` entry (a context of `.` makes it `true`).
- One spelling per meaning: an empty list and a list holding only
  `"**"` are load errors — write `false` / `true`.
- A `github_actions:` job's checkout is read from its workflow file
  (see Executors); `checkout:` on the job overrides that.
- `job_type: workflow` and `job_type: pipeline` take no `checkout:` (a
  load error): their jobs say what they read.
- **`checkout_fingerprint: !env NAME`** lets a consumed file stand for the
  checkout in the job's fingerprint. The job still gets every file
  `checkout:` names, but only that file's digest counts. Use it only with
  a build graph (Nx, Turborepo, Bazel) whose hash covers everything the
  job reads: a file it misses reuses an old build. Mounted `repos:` and
  image build contexts still count by their files. Not with `matrix:`,
  `repo:` or `github_actions:`.

## When a job runs

The job type decides it. `skip:` is deprecated: a job that still
writes it loads, the key is ignored, the board's Rules tab shows an
`ignored: skip` row, and `npx pipemesh check` warns
("<workload>.<job>: skip: is deprecated and ignored — the job type
decides: build reuses, deploy compares with its last success, task
always runs; remove it"). The JSON schemas no longer list it, so
editors flag it. Never write it; remove it when you edit a definition
that has it.

A build's or deploy's **fingerprint** hashes its definition,
parameters, the digests of what it consumes, the files it checks out,
and the versions of its secrets/config.

- **`build`** reuses the outputs of any earlier successful pass with
  the same fingerprint (shown as *reused*). PRs reuse trusted
  (default-branch/tag/pipeline) runs and their own, never another
  PR's; `reuse: trusted` reuses only passes a trusted run made.
- **`deploy`** skips when the fingerprint equals its own last
  *successful* run's (shown as *no changes*). After a failed or
  cancelled run it runs in full until one succeeds. Deploys exist only
  in pipelines (a workflow run has no earlier run to compare with).
- **`test`** reuses an earlier pass like a build; its fingerprint also
  covers the runs of the jobs it `needs:`.
- **`task`** runs every time.
- **`workflow`** runs every time; each build in its body reuses an
  earlier pass when it can and hands up that pass's artifacts.
- **`pipeline`** hands a revision over when something its child's jobs
  read from outside the child changed since the last one it handed over
  (below).

A build or deploy that reads nothing (no checkout, no consumes, no
consumed image, no `repos:`, no secrets or `vars:`) has a fingerprint of
its definition alone: it runs once and then is reused or shows
*no changes* on every revision. It loads, with a warning: list what it
reads in `checkout:`, or make it a `job_type: task`.

## Validations

A deploy names the checks of what it deployed under `validations:`:

```yaml
deploy_staging:
  job_type: deploy
  production: false
  stage: staging
  consumes:
    DIST: build/dist
  checkout:
    - deploy
  script: ./deploy/deploy.sh staging dist
  validations:
    smoke:
      checkout:
        - scripts/smoke.sh
      script: ./scripts/smoke.sh https://staging.example.com
```

- **They run once the deploy's script has succeeded**, side by side, each
  on its own runner. Until they finish the deploy is *validating*: newer
  revisions and the jobs that need the deploy wait, so each check sees
  the revision it is for.
- **Later jobs need the deploy**, never the validation: needing
  `deploy_staging` already waits for its validations. A job that needs
  `deploy_staging/smoke` loads, but never starts.
- **One fails:** the deploy is *validation failed* and its revision goes
  no further. What was deployed stays deployed until a rollback or the
  next revision. Each validation can be retried alone, with **Retry** in
  its panel.
- **A deploy with *no changes* doesn't validate again.** When only a
  validation changed (its files, its definition, a secret it uses), they
  all run against what is deployed, and nothing is deployed again.
- **Keys:** a `script:` or `uses:` with what it runs with (`setup`,
  `image`, `runner`, `env`, `vars`, `secrets`, `id_tokens`, `cache`,
  `timeout_seconds`), what it reads (`checkout`, `false` by default,
  `consumes`, `repos`) and `reports`. It gets nothing from the deploy:
  name its own secrets and tokens. No `job_type:`, `stage:`, `needs:`,
  `produces:` or `github_actions:`: each is a load error.
- **Only a `job_type: deploy` has them**, one that runs on GitHub Actions
  too, and not together with `allow_failure:` or `matrix:`. A preview
  deploy in a pull-request workflow is a `task`, so its smoke test is a
  `task` that needs it.
- **They hold the deploy for as long as they run.** A slow suite, or one
  over several deploys, is a `job_type: test` that `needs:` them.

## Runners

Pipemesh has no machine sizes. A runner is a name, and whoever operates
the instance decides which ones exist and what each is: its CPU, memory,
architecture, whether it has a Docker daemon, and which organizations may
use it. Never invent a name or quote specs from memory: `pipemesh check`
accepts any name, and a job that names a runner the organization isn't
offered waits, with the reason on its card.

- **pipemesh.io** offers `linux-arm64-*` and `linux-amd64-*`, each ending
  in `micro`, `small`, `medium`, `large` or `xlarge`, smallest first. All
  have a Docker daemon. A job without `runner:` runs on
  `linux-amd64-small`. Start there and move a job that runs out of memory
  one name up.
- **A self-hosted instance** has its own names and its own Default
  runner. They're listed in **Pipemesh admin → Runners**, with a
  description and the vCPU a job holds: ask the user, or their admin,
  before writing `runner:`. A job without one waits when the instance
  has no Default runner.
- **The organization's own**: `npx pipemesh runners list` (onboarding.md §6).

**Docker** (Testcontainers, `docker compose`, `docker build`, an `oci`
entry with `build:`) needs a runner with a daemon; no key turns one on.
Without it the `docker` CLI still does what needs none (`docker login`,
`docker buildx imagetools`).

**Usage** counts in vCPU-minutes: the job's time, rounded up to the
minute, times its runner's vCPU. The organization's own runners aren't
metered.

## Executors

A `build`, `test`, `deploy` or `task` names exactly one executor:

- **`script:`** (with `setup:`, `image:`, `services:`,
  `runner:`, `cache:`, `secrets:`, `id_tokens:`): a runner of the
  instance's, or your own (`runner: <name>`).
- **`uses:`**: a component, which brings the execution keys.
- **`github_actions:`**: an Actions workflow, dispatched and waited for.
  The executor is where the job runs, not what it is: a deploy that
  runs on Actions is a `job_type: deploy`.

```yaml
deploy_prod:
  job_type: deploy
  production: true
  stage: production
  needs:
    - deploy_staging
  consumes:
    DIST: build/dist                       # fetched in the run with pipemesh/consume@v1
  github_actions:                          # or just: github_actions: deploy.yml
    workflow: deploy.yml
    inputs:
      environment: production
```

- `github_actions:` takes `workflow` (the file under
  `.github/workflows`, or its numeric id), `ref` and `inputs` (≤ 8;
  `pipemesh_sha` and `pipemesh_run` are reserved). The
  job takes `consumes:`, `produces:` (an entry `dist: file` under
  `produces:` imports the run's Actions artifact named `dist`) and
  `reports:`, and none of
  `script`, `setup`, `uses`, `image`, `services`, `runner`,
  `secrets`, `id_tokens`, `cache`, nor an `oci` entry with `build:` or `verify:` — secrets stay in GitHub.
- **Its checkout is read from the workflow file** at each revision,
  over every job of it and of each local reusable workflow it calls:
  `actions/checkout` with `sparse-checkout:` → those directories (plus
  the root files, in cone mode); without it → `true`; no checkout of
  this repository → nothing; a remote reusable workflow, a numeric id,
  or a `sparse-checkout:` with a negation → `true`. The workflow files
  are always part of the fingerprint, so editing the workflow re-runs
  the job. `checkout:` on the job overrides the derivation. Pipemesh
  can't enforce an Actions run's checkout: a narrowed one is a promise
  the workflow keeps.
- The workflow must accept `workflow_dispatch` with inputs
  `pipemesh_sha` and `pipemesh_run` (patterns.md §6).

## job_type: workflow and job_type: pipeline

```yaml
ci:                                      # run a body as one node; the job waits for its verdict
  job_type: workflow
  stage: verify
  body: !include .pipemesh/ci.yaml       # a type: workflow body; or !ref <definition>, or inline

orders:                                  # hand the revision to a child pipeline (pipelines only)
  job_type: pipeline
  stage: dispatch
  body: !ref service                     # a type: pipeline body
  with:                                  # the values of the body's params:
    service: orders
```

- Both take `body:` (the child's body), `with:`, `env:`, `stage:`,
  `needs:`, `timeout_seconds:`, `allow_failure:`, `matrix:` and `was:` —
  none of the executor keys, no
  `consumes:`, `checkout:` or `reports:` (each a load error: the body's
  jobs say what they read and report), and no `produces:`: consumers
  name the body's artifacts by path (`ci/build/dist`).
- **`job_type: workflow`** always runs. The jobs in its body reuse
  what they can: a build whose fingerprint matches an earlier pass
  hands up that pass's artifacts. There is no whole-workflow reuse.
- **`job_type: pipeline`** hands a revision over when something its
  child's jobs read from outside the child changed since the last one it
  handed over: files they check out, `../` artifacts, exports, images,
  Settings variables and secrets. The body's text, `with:` and `env:`
  count too. It settles as *Dispatched*; the child promotes the revision
  on its own board.
  - A child whose build checks out the whole repository receives every
    revision that changes a file, unless the build has a
    `checkout_fingerprint:`.
  - A child's `repos:` can be compared only when the parent declares
    them too; otherwise every revision is handed over.
  - A `task` in the child runs only on the revisions the child receives.
  - After a failed job in the child, retry it there: a revision that
    changes nothing the child reads isn't handed over to try again.
- **`params:` and `with:`** let one body serve many services. The body
  declares its params as a component does; `${{ params.<name> }}` works in
  any of its strings, `consumes:` and `checkout:` included, and is
  replaced when the definition loads. A body reads its own params only,
  and one run by its own entry is passed nothing, so its params need
  defaults.
- Inside a body, a consume of `../build/jar` names the parent's `build`
  job's `jar` entry: the parent job waits for `build`, and a new digest
  hands the revision over. Never write `consumes:` on the parent job for
  it.
- The child lives under the parent: `…/repo/-/pipeline/<job>`.

## Ordering

**A job waits only for what it names**: the jobs in `needs:` and the
producers of what it `consumes:` (for a `job_type: workflow`/`pipeline`
job, the producers of what its body reaches with `../`). A job that names nothing starts with
the revision, whatever its stage. When translating stage-ordered CI
(GitLab, Jenkins stages, CircleCI workflows), add the `needs:` edges
explicitly. Cycles are load errors.

Entries (`produces:`) reach only the jobs that `consumes:` them by
name — `needs:` orders but hands nothing over. A production deploy
that needs staging still consumes the build's output itself.

Reports (`reports:`) are for people, not jobs: test results as a site,
a coverage summary, a screenshot. Declare them on the jobs that write
them (test, lint, e2e), pointing at the tool's own output directory or
file (`build/reports/tests/test`, `coverage/index.html`'s directory,
`playwright-report`). Consuming a report is a load error.

## matrix

```yaml
test:
  job_type: build
  stage: test
  matrix:
    stream:
      - aws
      - docker
    arch:                           # 2×2 = 4 jobs: test[stream=aws,arch=amd64], …
      - amd64
      - arm64
  checkout:
    - streams/${{ matrix.stream }}
  script: ./test.sh ${{ matrix.stream }} --arch ${{ matrix.arch }}
```

- `as: jobs` (default): sibling jobs, each with its own cursor — one
  broken lane doesn't block the others. Under `needs:`, `test` = all
  variants; `test[stream=aws]` = a slice; `test[stream=aws, arch=arm64]`
  = one. The structured form names the job and the slice:

  ```yaml
  needs:
    - job: test
      matrix:
        stream: aws
  ```
- `as: workflow`: one node over a generated child workflow, one verdict
  (the CI-matrix shape); reference only the node.
- `${{ matrix.x }}` interpolates at load (also in `checkout:`);
  shell-safe names are also variables (`$stream`). Values may not
  contain `[ ] , =`. Cap: 256.
- Lane-to-lane: a `needs:` item `test[stream=${{ matrix.stream }}]`.
  In a block list a selector needs no quotes; quote an item that starts
  with a YAML indicator (`*`, `&`, `!`, `[`, `{`).

## Components

```yaml
deploy_production:
  job_type: deploy
  production: true
  stage: production
  consumes:
    APP_IMAGE: image/app                            # $APP_IMAGE = <repo>@sha256:…
  checkout:
    - charts/app                                    # what the component's script reads
  uses: ./.pipemesh/components/eks-deploy.yaml      # a type: component file, or a registry component: aws/role@1
  with:
    cluster: prod
    replicas: 4
```

```yaml
# .pipemesh/components/eks-deploy.yaml
# yaml-language-server: $schema=https://pipemesh.io/api/meta/pipemesh-component.schema.json
type: component
name: eks-deploy
params:
  cluster:
    type: string                                    # a param's type: string, int, bool, list
    required: true
  replicas:
    type: int
    default: 2
job:
  image: ghcr.io/acme/deploy-tools@sha256:…   # helm + kubectl, and bash, git, curl, tar
  script: |
    helm upgrade app charts/app --kube-context ${{ params.cluster }} \
      --set image="$APP_IMAGE" --set replicas=${{ params.replicas }}
```

- A component starts with `type: component` and `name: <name>`; the
  rest is `params:` and `job:`. (A param's `type:` is its value type,
  unrelated to the component's shape.)
- Placement keys (`type`, `job_type`, `checkout`, `stage`, `needs`,
  `reuse`, `runner`, timeouts, `consumes`, `produces`, `secrets`, `cache`)
  stay on the job; execution keys (`script`, `setup`,
  `image`, `services`) belong to the component — declaring one beside
  `uses:` is a load error. The job's `checkout:` must cover what the
  component's script reads.
- No inheritance or overriding. To vary behaviour, add a param.
- `setup:` steps must be script-only components; they run before
  `script`.
- A component may declare `id_tokens:` in its `job:` (params
  interpolate): the identity tokens it needs, which join the job's. It
  reads its token from that variable. A name the job or another component
  also declares must name the same audiences.

Registry components (`uses: <stream>/<name>@<major>`, resolved from
`ghcr.io/pipemesh/components`, pinned by digest):

| component | params (required **bold**) | what it does |
| --- | --- | --- |
| `aws/role@1` | **arn**, **region**, audience | declares an identity token for `audience` (`AWS_ROLE_ID_TOKEN`) → assumes an AWS role; every later AWS call uses it (setup step) |
| `vercel/turborepo-token@1` | **team**, policy_id | declares an identity token for `https://vercel.com/<team>` (`VERCEL_ID_TOKEN`) → Vercel → exports `TURBO_TOKEN` (setup step) |
| `turbo/remote-cache@1` | **team**, api, token_var | points turbo at a remote cache; read-only on PRs (setup step) |
| `turbo/fingerprint@1` | **image**, install, turbo, task, deployables, extra, out | one fingerprint per Turborepo package (a `build` job; checkout `true`) |
| `nx/fingerprint@1` | **image**, install, with_target, targets, extra, out | one fingerprint per Nx project (a `build` job; checkout `true`) |
| `bazel/fingerprint@1` | image, targets, extra, out, bazel | one fingerprint per deployable Bazel package (a `build` job; checkout `true`) |
| `bazel/remote-cache@1` | url, header, secret_var, results_url, bes_backend | Bazel remote cache (BuildBuddy default); PRs never upload (setup step) |
| `docker/build-push@1` | **image**, tag, context, dockerfile, registry, username_var, password_var | docker login + build + push one tag (for a CI image your jobs run in, prefer an `oci` entry with `build:`) |
| `node/pnpm@1` | version | corepack-provisioned pnpm (setup step) |
| `codecov/upload@1` | token_var | Codecov CLI upload (setup step) |
| `slack/message@1` | **text**, webhook_var | post to a Slack incoming webhook (setup step) |

## Other repositories

```yaml
pipeline:
  type: pipeline
  repos:
    infra: github.com/acme/infra           # followed on the branch it was added with
  stages:
    - deploy
  jobs:
    apply:
      job_type: deploy
      production: false
      stage: deploy
      repo: infra                           # works in infra: its checkout is infra's paths
      checkout:
        - envs/staging
        - modules
      repos:
        $self:                              # the pipeline's own repository at ./app, only config/
          mount: app
          checkout:
            - config
      script: cd envs/staging && terraform apply -auto-approve
```

Values under the body's `repos:` are repository paths (strings). Each
revision pins a commit of every declared repository; a push to any of
them starts a revision. Declared repositories must be reachable by the
same Pipemesh organization's connection. A mount (`repos:` on a job) needs
`mount:` and `checkout:` (`true` or a list — a mount exists to be
read). Secrets, config and commit statuses stay the pipeline
repository's.

## Renaming jobs

A pipeline job keeps history under its name. When a rename is part of
the change, keep history with `was:`:

```yaml
deploy_prod:
  job_type: deploy
  production: true
  was: deploy_production     # takes over its cursor and runs, once
```

When editing an existing definition, prefer keeping job names.

## Removed keys

Pipemesh rejects the older grammar with a message naming the
replacement:

| Old | Now |
| --- | --- |
| `kind:` on a job | `job_type:`, same values (`job_type:` and `kind:` together is an error too) |
| `component: <name>` at the top of a component | `type: component` and `name: <name>` |
| a standalone body, job or component without `type:` | the load error names its shape: add `type: workflow`, `pipeline`, `job` or `component` |
| `kind: pipeline` / `kind: workflow` at the top of a body | `type: pipeline` / `type: workflow`, matching where the body is used |
| `paths:` on a job | `checkout:` (an empty `paths:` → `checkout: false`; no `paths:` → `checkout: true`, which only a build defaults to) |
| `delegate:` with `type: workflow` or `type: pipeline` and `params:` (`body`, `variables`) | `job_type: workflow` / `job_type: pipeline` with `body:`, `env:` or the body's `params:` and `with:` on the job |
| `delegate:` with `type: github_actions` and `params:` (`workflow`, `inputs`) | `github_actions:` (`workflow`, `inputs`) on a build, deploy or task |
| `trigger:` | as `delegate:` |
| `paths:` in a mount under a job's `repos:` | `checkout:` |
| a job without `job_type:` | a load error naming the first untyped job: give every job its `job_type:` (nothing defaults to `task`) |
| `workload:` on a job | `body:` (`!ref`, `!include` or inline) |
| `artifacts:` on a job | a `produces:` entry on the job that writes the files, named under `consumes:` by each job that reads them |
| `github_actions:` with `artifacts:` | a `produces:` file entry (`dist: file`): it imports the run's Actions artifact of the same name |
| `consumes:` on a `job_type: workflow`/`pipeline` job | the body's jobs consume the parent's artifacts with `../` (`../build/jar`) |
| `checkout:` on a `job_type: workflow`/`pipeline` job | nothing: its body's jobs say what they read |
| `fingerprint:` on a pipeline job | still loads, and is going away: remove it. What its child's jobs read decides. For `artifacts: [graph/<service>]`, give the child's build `consumes: { INPUTS: ../graph/${{ params.service }} }` and `checkout_fingerprint: !env INPUTS`; for `checkout: [<dirs>]`, list the directories in the child jobs' own `checkout:` |
| `publish:` | an image Pipemesh builds is a `produces:` entry with `type: oci` and `build: <directory>`; an image only your jobs use the script pushes to `$(pipemesh place <key>)`; any other the script pushes and records with `pipemesh produce` |
| `tags:` (runner labels) | `runner:`, one runner by name |
| `dockerd:` | gone: a Docker daemon is the runner's. Drop the key, and name a runner that has one under `runner:` when the job's doesn't |
| `rules:` | `checkout:` lists what the job reads, and `job_type:` decides when it runs |
| `config:` | the names under `vars:` (`vars: [NAME]`) |
| `variables:` | `env:` (literals) and `vars:` (names read from Settings) |
| `NAME: !settings` under `variables:` | `vars: [NAME]` |
| `image: !var NAME` | `image: !env NAME` |
| `image_from: <job>/<key>` | `consumes: { NAME: <job>/<key> }` and `image: !env NAME` |
| `skip:` on a job | deprecated, not rejected: it loads, is ignored and `npx pipemesh check` warns. Remove it; the job type decides (a build reuses, a deploy compares with its last success, a task always runs). A job that must run every time is a `task` |
| `sources:` | `checkout:` |

## Editor validation

Add the modeline at the top of each file — definition:
`# yaml-language-server: $schema=https://pipemesh.io/api/meta/pipemesh-definition.schema.json`;
`.pipemesh/*.yaml` bodies: `…/pipemesh-body.schema.json`;
components: `…/pipemesh-component.schema.json`. In VS Code settings, add
`!include scalar`, `!ref scalar` and `!env scalar` to
`yaml.customTags`.
