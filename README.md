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
