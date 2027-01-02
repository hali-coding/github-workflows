# github-workflows

Reusable GitHub Actions workflows for the `hali-coding` repos. A repo calls one from a job in its own workflow:

```yaml
jobs:
  workflows:
    name: Workflows
    uses: hali-coding/github-workflows/.github/workflows/actionlint.yml@<sha> # v1.0.0
```

- **Pin the full commit SHA** of a [release](https://github.com/hali-coding/github-workflows/releases), with its version in the comment. This prints the SHA: `gh api repos/hali-coding/github-workflows/commits/v1.0.0 --jq .sha`
- **Triggers, path filters, `concurrency` and `permissions`** belong in the calling repo. A called workflow cannot get more permissions than its caller gives it.
- **Pass secrets by name**, not with `secrets: inherit`.
- **The check on a pull request** is named after both jobs, such as `Workflows / Workflow lint`. Use that name in `required_checks` in [github-config](https://github.com/hali-coding/github-config).

## Workflows

### `actionlint.yml`

Checks the repo's workflows with [actionlint](https://github.com/rhysd/actionlint), and the scripts in them with [ShellCheck](https://www.shellcheck.net). It installs both with [mise](https://mise.jdx.dev), at versions pinned here, and ignores the repo's own `mise.toml`.

Needs `contents: read`.

| Input | Default | |
|---|---|---|
| `shellcheck-opts` | none | Extra ShellCheck options, such as `--severity=warning --exclude=SC2087` |

### `pr-title.yml`

Checks that the title of a pull request is a [Conventional Commit](https://www.conventionalcommits.org), because a squash merge turns it into the commit message. Every repo calls it from `.github/workflows/required.yml`:

```yaml
name: Required

on:
  pull_request:
    types: [opened, reopened, synchronize, edited] # edited: the title can change

permissions: {}

concurrency:
  group: required-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  required:
    name: Required
    uses: hali-coding/github-workflows/.github/workflows/pr-title.yml@<sha> # v1.5.0
```

Needs no permissions. Keep the job name, because [github-config](https://github.com/hali-coding/github-config) requires the check `Required / PR title` in every repo. The types are `build`, `chore`, `ci`, `deps`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style` and `test`.

### `vite.yml`

Checks and builds a Vite project. It installs the tools in the repo's `mise.toml`, caches the npm or pnpm downloads, and runs one mise task, so the same command works on your own machine. A minimal `mise.toml`:

```toml
[tools]
node = "26"

[tasks.ci]
description = "Install the packages, build and test"
run = ["npm ci", "npm run build", "npm test"]
```

Needs `contents: read`. The check is named `<your job> / Build and test`.

| Input | Default | |
|---|---|---|
| `task` | `ci` | The mise task to run. It also installs the packages |
| `artifact-path` | none | Folder to upload as the artifact `dist`, kept for 7 days |
| `ref` | none | Commit to build instead of the one that started the run, such as for a rollback. It must be on the default branch |

### `static-deploy.yml`

Uploads a built static site to a server with rsync over SSH. It never builds anything, so npm packages do not run next to the key:

```yaml
jobs:
  build:
    name: Build
    uses: hali-coding/github-workflows/.github/workflows/vite.yml@<sha> # v1.4.0
    with:
      artifact-path: dist

  deploy:
    name: Deploy
    needs: build
    uses: hali-coding/github-workflows/.github/workflows/static-deploy.yml@<sha> # v1.4.0
    with:
      environment: test
    secrets:
      SERVER_HOST: ${{ secrets.SERVER_HOST }}
      SERVER_USER: ${{ secrets.SERVER_USER }}
      SERVER_KEY: ${{ secrets.SERVER_KEY }}
      SERVER_KNOWN_HOSTS: ${{ secrets.SERVER_KNOWN_HOSTS }}
```

Needs `contents: read`, for the build. Limit the environment to `main`, and give the caller a `concurrency` group per environment that does not cancel.

| Input | Default | |
|---|---|---|
| `environment` | required | GitHub environment with the settings below |
| `artifact` | `dist` | Artifact with the site, from an earlier job in the same run |

Set these in the **environment**, not in the repo. The run fails early if one is empty.

| Setting | Kind | |
|---|---|---|
| `SERVER_HOST`, `SERVER_USER` | Secret | Where to log in. Secrets, because the logs of a public repo are public |
| `SERVER_KEY` | Secret | Private key, one per environment |
| `SERVER_KNOWN_HOSTS` | Secret | The server's host key, as a `known_hosts` line for `SERVER_HOST` |
| `SITE_HOST` | Variable | Public host name of the site |

On the server, limit the key to the site's folder with a line like this in `authorized_keys`. The workflow uploads to `/`, which `rrsync` maps to that folder:

```
restrict,command="rrsync -wo /path/to/site" ssh-ed25519 AAAA...
```

Everything else in that folder is deleted. After the upload, the public page is compared with the build. A difference is only a warning, because a proxy such as Cloudflare may refuse GitHub's machines or change the page.

### `release-please.yml`

Runs [release-please](https://github.com/googleapis/release-please): it keeps a release pull request open, and creates the tag and the release when that is merged. The repo needs a `release-please-config.json` and a `.release-please-manifest.json`. Building and publishing stay in the calling repo:

```yaml
on:
  push:
    branches: [main]

concurrency:
  group: release # not cancelled: a run may already have created the tag

jobs:
  release-please:
    name: Release
    uses: hali-coding/github-workflows/.github/workflows/release-please.yml@<sha> # v1.2.0
    permissions:
      contents: write
      pull-requests: write
    secrets:
      RELEASE_PLEASE_TOKEN: ${{ secrets.RELEASE_PLEASE_TOKEN }}

  publish:
    needs: release-please
    if: needs.release-please.outputs.released == 'true'
    # ...
```

Needs `contents: write` and `pull-requests: write`.

| Secret | |
|---|---|
| `RELEASE_PLEASE_TOKEN` | Optional. A fine-grained token with write access to contents and pull requests. Without it, the checks on the release pull request fail to start until you re-run them by hand. The workflow fails once the token expires |

| Output | |
|---|---|
| `released` | `true` if this run created a release, otherwise empty |
| `tag`, `version` | Of that release, such as `v1.2.3` and `1.2.3` |
| `pr-branch` | Branch of the release pull request, if this run opened or updated one |

### `terraform-lint.yml`, `terraform-plan.yml` and `terraform-apply.yml`

Plan a pull request, and apply exactly that plan when it is merged. [github-config](https://github.com/hali-coding/github-config) uses them, and its README describes the whole process. The workflows only run the repo's own mise tasks, so its `mise.toml` must define these:

| Task | Used by | What it must do |
|---|---|---|
| `lint` | lint | Lint the code, without any secrets |
| `init` | plan, apply | Connect to the state |
| `plan` | plan | Save a plan |
| `save-plan` | plan | Store the saved plan under the contents of the commit |
| `report-plan` | plan | Show the plan on pull request `PR_NUMBER`. `JOB_STATUS` says whether it worked |
| `fetch-plan` | apply | Get the plan stored for this commit. Write `apply=true` to `$GITHUB_OUTPUT` if it changes anything |
| `apply` | apply | Apply the saved plan |
| `report-apply` | apply | Show the result. The output of `apply` is in `terraform.apply.log`, if it ran |

Call plan on `pull_request` and apply on `push` to `main`. Lint needs `contents: read`. The other two also need `pull-requests: write`, a `concurrency` group that never cancels, because a killed run can leave the state locked, and these secrets:

| Secret | |
|---|---|
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | For the S3 or R2 bucket with the state and the saved plans |
| `GH_TOKEN` | GitHub token for the Terraform providers. Only the plan and apply steps get it |

Pull requests from Dependabot are not planned, because they get no secrets.

## Changing a workflow

Open a pull request with a [Conventional Commits](https://www.conventionalcommits.org) title. After merging, release-please opens a release pull request, and merging that one creates the release. Removing or renaming an input, secret or job breaks callers, so mark it as a breaking change (`feat!:`).
