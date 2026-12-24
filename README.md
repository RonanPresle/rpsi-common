# rpsi-common

Reusable GitHub Actions workflows shared by the RonanPresle repos.

## Credentialed jobs run only rpsi-common steps

The jobs that hold AWS credentials (the deploy job of `cd.yml` and the job of `cdk-diff.yml`) never check out the caller, never install its dependencies and never run a caller action. They download a synthesized `cdk.out` artifact and run the `aws-cdk` CLI on it. The CLI version is pinned in one place: `.github/actions/cdk-cli/action.yml`.

## `cd.yml`

Builds the app, diffs it, then deploys the same artifact.

Caller contract:

- Permissions: `contents: read` and `id-token: write`.
- A GitHub Environment named `<env>`.
- Workflow-level `concurrency: { group: cd-<env>, cancel-in-progress: false }`.
- Local composite actions, used only by the uncredentialed `build` job: `./.github/actions/ci` (checks) and `./.github/actions/build` (inputs `app`, `env`, `cdk-directory`; synthesizes into `<cdk-directory>/cdk.out`).
- Repo-root `package.json`, `pnpm-lock.yaml` and `.nvmrc`, for the `build` job.

Inputs: `app` (required), `env` (default `dev`), `cdk-directory` (default `infra`), `aws-account-id`, `aws-region`, `cdk-args` (extra diff arguments).

Artifacts: the workflow uploads `cdk-out-<env>` itself. The deploy job uploads `deploy-outputs-<env>`, the `--outputs-file` JSON of `cdk deploy --all --app cdk.out --require-approval never`, keyed by stack name.

Roles: the diff job assumes `<env>-<app>-github-diff`, the deploy job assumes `<env>-<app>-github`.

## `cdk-diff.yml`

Runs `cdk diff --method=template --app cdk.out` and posts a sticky PR comment (`output: comment`) or a job summary (`output: summary`).

Caller contract:

- Permissions: `contents: read` and `id-token: write`, plus `pull-requests: write` for `output: comment`.
- `cdk-out-artifact` (required): the name of an artifact holding a synthesized `cdk.out`, uploaded by an earlier job (for example `ci.yml` with its `cdk-out-artifact` input). It is the only thing the job takes from the caller.

Inputs: `app` (required), `cdk-out-artifact` (required), `env`, `aws-account-id`, `aws-region`, `cdk-args`, `title`, `output`. `cdk-directory` is ignored.

Role: `<env>-<app>-github-diff`.

To diff a second app (for example platform-infra's admin app), upload its `cdk.out` under another artifact name and call the workflow again with that name, `output: summary` and its own `title`.

## `ci.yml`

Checks out the caller, runs `./.github/actions/ci` and optionally uploads `<cdk-directory>/cdk.out` as `cdk-out-artifact`. It holds no credentials.

## Preview workflows

`preview-deploy.yml`, `preview-destroy.yml` and `preview-sweep.yml` give each pull request its own stack, `pr-<n>-<app>`, in the dev account. They follow the consumer contract in platform-infra's preview README (`infra/src/preview/README.md`), whose roles trust these exact files on `main`: the OIDC `job_workflow_ref` names the workflow file, so each credentialed job stays in the file the role trusts. Callers reference them as `RonanPresle/rpsi-common/.github/workflows/<file>@main`.

No credentialed job runs PR code. In `preview-deploy.yml` the `build` job runs the PR's install, checks and synth with no `id-token`, and uploads `cdk-out-pr-<n>`. The `deploy` job declares `environment: preview`, checks out nothing and runs only the pinned `aws-cdk` on that artifact. The stack name comes from `github.event.pull_request.number` and the `app` input, never from PR content. There is no seeding step.

All three take these inputs: `app` (required, the repo name: roles are `preview-<app>-*`), `aws-account-id` (default `288497659558`) and `aws-region` (default `ca-central-1`). `preview-deploy.yml` also takes `cdk-directory` (default `infra`).

### `preview-deploy.yml`

Call it on `pull_request` `opened`, `synchronize` and `reopened`, drafts included. It deploys on every push and a preview lives until its PR closes; `gh run rerun` redeploys.

- Skips (at job level, so the check reports as skipped, which counts as passing): PRs whose files are all under `docs/` or `.claude/` or are `*.md`; fork PRs; Dependabot PRs. Dependabot runs get a read-only token and no `preview` environment secrets, so they can't deploy.
- Artifacts: `cdk-out-pr-<n>` and `deploy-outputs-pr-<n>` (the `--outputs-file` JSON, keyed by stack name, so e2e reads `."pr-<n>-<app>".AppUrl`).
- The `preview` environment's deployment URL is set to the stack's `AppUrl` output.
- Role: `preview-<app>-github`.

### `preview-destroy.yml`

Call it on `pull_request` `closed`. It deletes `pr-<n>-<app>` through the exec role, and does nothing if the stack doesn't exist. Role: `preview-<app>-github-teardown`.

### `preview-sweep.yml`

Call it on `schedule` (`0 6 * * *`, 06:00 UTC) and `workflow_dispatch`, from the consumer's `main` only. It lists the `pr-<n>-<app>` stacks, reads each PR's state with `GITHUB_TOKEN`, and deletes the stacks whose PR is closed, retrying `DELETE_FAILED` ones. Open PRs get no TTL. Role: `preview-<app>-github-teardown`.

### Concurrency

Deploy and destroy set the workflow-level group `preview-pr-<n>` with `cancel-in-progress: false` themselves, so a destroy waits for an in-flight deploy and GitHub keeps only the newest pending run. Callers must not set a group with that name: the same group on the caller and the called workflow deadlocks. GitHub keeps only the newest pending run per concurrency group, so a pending destroy can be replaced by a later pending deploy; the daily sweep is the backstop.

### What a consumer must set up

1. A repo block with `preview: {}` in platform-infra's `infra/config/repos/`, deployed by the admin (creates the roles).
2. A GitHub Environment named `preview`, with no branch restriction, holding the e2e secrets `E2E_USER_EMAIL` and `E2E_USER_PASSWORD`.
3. `run_workflows_from_fork_pull_requests` and `send_write_tokens_to_workflows` off.
4. The local composite actions `./.github/actions/ci` and `./.github/actions/build` (inputs `app`, `env` = `pr-<n>`, `cdk-directory`; synthesizes into `<cdk-directory>/cdk.out` a stack named `pr-<n>-<app>`), plus repo-root `package.json`, `pnpm-lock.yaml` and `.nvmrc`. The synth uses the preview `DefaultStackSynthesizer` block and `aws:cdk:version-reporting: false` from platform-infra's preview README.
5. Three caller workflows on `main`:

```yaml
# preview.yml
on:
  pull_request:
    types: [opened, synchronize, reopened]
permissions:
  contents: read
  pull-requests: read
  id-token: write
jobs:
  deploy:
    uses: RonanPresle/rpsi-common/.github/workflows/preview-deploy.yml@main
    with:
      app: <repo>
```

```yaml
# preview-destroy.yml
on:
  pull_request:
    types: [closed]
permissions:
  contents: read
  id-token: write
jobs:
  destroy:
    uses: RonanPresle/rpsi-common/.github/workflows/preview-destroy.yml@main
    with:
      app: <repo>
```

```yaml
# preview-sweep.yml
on:
  schedule:
    - cron: '0 6 * * *'
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
  id-token: write
jobs:
  sweep:
    uses: RonanPresle/rpsi-common/.github/workflows/preview-sweep.yml@main
    with:
      app: <repo>
```
