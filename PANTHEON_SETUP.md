# Pantheon Workflow Setup

Use the reusable workflows in this repository to configure Pantheon deployment without copying their implementation into every project. Start with the example callers in [`pantheon/workflow-templates/.github/workflows`](./pantheon/workflow-templates/.github/workflows).

The three project workflow files should contain only the project’s event triggers, branch filters, concurrency policy, and values passed to the shared workflows. Shared Terminus setup, environment-name validation, code sync waits, progress output, and environment promotion live in `auto-deploy`.

## 1. Add repository variables

In the project repository, open **Settings → Secrets and variables → Actions → Variables** and add:

| Variable | Required when | Value |
| --- | --- | --- |
| `PANTHEON_SITE_ID` | Deploying repository code | Pantheon site UUID, used for the Git connection. |
| `PANTHEON_SITE_SLUG` | Deploying, managing Multidev, or promoting | Pantheon site slug used by Terminus. |
| `WORDPRESS_THEME_BUILD_DIRECTORIES` | Building theme assets | Comma-separated theme directory names under `wp-content/themes`; list only themes that need a build. |

## 2. Add repository secrets

In **Settings → Secrets and variables → Actions → Secrets**, add:

| Secret | Required when | Purpose |
| --- | --- | --- |
| `PANTHEON_MACHINE_TOKEN` | All Pantheon workflows | Terminus authentication. |
| `PANTHEON_SSH_PRIVATE_KEY` | Deploying GitHub code | SSH authentication to the Pantheon Git endpoint. |
| `GH_PKG_REGISTRY_AUTH_TOKEN` | A theme build installs private GitHub packages | Authentication for npm package downloads. |

Never store site IDs, slugs, branch names, or directory paths as secrets; they are configuration and belong in repository variables.

## 3. Configure the deployment workflow

The deploy workflow in the template calls the shared `pantheon-deploy.yml` workflow. It sends code from `develop` to Pantheon Dev and code from `multidev/*` or `feature/multidev/*` to the matching Multidev. The shared workflow waits for Pantheon code sync and prints a periodic elapsed-time heartbeat.

Set `WORDPRESS_THEME_BUILD_DIRECTORIES` to a comma-separated list of theme directory names that need built assets, for example `site,blocks`. The shared workflow looks under `wp-content/themes` and runs `npm ci` and `npm run build` separately in each listed directory before deploying. Leave the variable empty when no theme build is needed.

If the project has a required check such as PHPCS, run it in the project workflow first and pass its checked commit as `source_sha`. Project-specific checks and build commands remain in the project; Pantheon deployment mechanics remain shared.

## 4. Configure Multidev events

The Multidev caller listens for branch creation/deletion and can expose a `workflow_dispatch` input for manual creation. It passes the action and branch to the shared workflow. `auto-deploy` validates the branch-to-environment name, creates or deletes the Pantheon environment, and on create deploys the branch code and waits for sync.

Supported branch forms are `multidev/<name>` and `feature/multidev/<name>`. The Pantheon environment segment must be lowercase letters/numbers/hyphens, start with a letter or number, and be at most 11 characters.

## 5. Configure environment promotions

The promote-code caller listens for pushes to `develop`, `staging`, and `main`, and for a merged Multidev pull request into `develop`:

- Merging a Multidev PR into `develop` waits for that exact `develop` deployment to finish, then runs `terminus multidev:merge-to-dev` and waits for the Dev code sync.
- A direct Git merge commit into `develop` is detected when its merge message identifies the `multidev/*` or `feature/multidev/*` source branch; the shared workflow waits for the `develop` deployment before merging that Pantheon Multidev to Dev. Ordinary `develop` pushes are no-ops in this workflow. PR merge commits are handled only by the PR event to avoid duplicate merges.
- A `staging` push waits for the exact `develop` deployment workflow run to finish, then promotes Pantheon Dev to Test and waits for that sync.
- A `main` push waits for the exact `staging` workflow run to finish, then promotes Pantheon Test to Live and waits for that sync.

Use a pull request when possible. Fast-forward commits do not preserve the source branch identity, so the workflow cannot reliably infer which Multidev should be merged unless the commit history identifies it.

Merging a PR into `staging` or `main` creates the same push event, so only one promotion path is needed for those branches. The shared promotion workflow receives the project workflow filenames as inputs when a project uses non-default names.

## 6. Optional: use WordPress Autopilot

WordPress Autopilot can test plugin updates on a separate Pantheon Multidev and promote eligible changes through project branches. Its variables, secrets, checks, and setup are documented in the [Pantheon Autopilot setup guide](https://github.com/padillaco/wordpress-autopilot-updater/blob/main/PANTHEON_AUTOPILOT_SETUP.md).

## Reusable workflow access and version pinning

The examples use `@main` so a project can try the current implementation while configuring it. For production, pin calls to a validated release tag or immutable commit SHA. If `auto-deploy` is private, allow the consuming repository to use its reusable workflows in the organization’s Actions settings.
