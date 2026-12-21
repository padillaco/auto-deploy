# WP Engine Git-push Deployment Setup

Use the shared workflow template at [`wpengine/workflow-templates/.github/workflows/wpengine-deploy.yml`](./wpengine/workflow-templates/.github/workflows/wpengine-deploy.yml) to call the reusable [`wpengine-deploy.yml`](./.github/workflows/wpengine-deploy.yml) workflow. The project workflow stays small; shared build and GitPush logic lives in `auto-deploy`.

WP Engine GitPush accepts code pushes but does not promote code between environments. The shared action selects a destination from the source branch and completes when the Git push succeeds; it does not wait for a separate runtime deployment or provide a platform promotion step. Each environment gets its own push when its mapped source branch is updated.

## 1. Add repository variables

In the project repository, open **Settings → Secrets and variables → Actions → Variables** and add:

| Variable | Required when | Value |
| --- | --- | --- |
| `WPENGINE_DEVELOPMENT_ENV` | Deploying to development | WP Engine Git endpoint slug for the development install. |
| `WPENGINE_STAGING_ENV` | Deploying to staging | WP Engine Git endpoint slug for the staging install. |
| `WPENGINE_PRODUCTION_ENV` | Deploying to production | WP Engine Git endpoint slug for the production install. |
| `WORDPRESS_THEME_BUILD_DIRECTORIES` | Building theme assets | Comma-separated theme directory names under `wp-content/themes`; include only themes that need a build. |

Set the environment slugs as repository variables, not secrets. The branch names are configured in the project workflow. A Git endpoint slug such as `ussec20dev` is different from a hostname such as `ussecdev.wpenginepowered.com`; use the slug shown in WP Engine's GitPush instructions. For the optional Autopilot install variable, use the [Autopilot setup guide](https://github.com/padillaco/wordpress-autopilot-updater/blob/main/WPENGINE_AUTOPILOT_SETUP.md).

## 2. Add repository secrets

In **Settings → Secrets and variables → Actions → Secrets**, add:

| Secret | Required when | Purpose |
| --- | --- | --- |
| `WPENGINE_SSH_PRIVATE_KEY` | Deploying code | Private half of the SSH key authorized for GitPush on the target WP Engine environment(s). |
| `GH_PKG_REGISTRY_AUTH_TOKEN` | Theme build downloads private GitHub packages | Authentication for npm package downloads. |

If a single public key is installed for all environments, one private-key secret can serve each. If WP Engine has different keys per environment, use separate secrets and adjust the workflow so the matching one is passed to each deployment.

## 3. Add and configure the deployment workflow

Copy the template into the project as `.github/workflows/wpengine-deploy.yml`. Set its push filter and matching `source_*_branch` inputs to the project's development, staging, and production branch names. A merged pull request to one of those branches already creates a push event, so do not add a second pull-request-closed trigger that could deploy the same commit twice.

The template builds theme assets for every name in `WORDPRESS_THEME_BUILD_DIRECTORIES`, always under `wp-content/themes`. Use a comma-separated list such as `site,blocks`; each listed directory must contain a committed `package-lock.json`. Leave the variable empty when no theme build is needed. Add project-specific linting, PHPCS, or other required checks before the deployment step.

The reusable workflow accepts these deployment inputs:

| Input | Meaning |
| --- | --- |
| `source_development_branch`, `source_staging_branch`, `source_production_branch` | Project branches mapped to deployment tiers. |
| `wpengine_development_env`, `wpengine_staging_env`, `wpengine_production_env` | WP Engine Git endpoint slugs for the corresponding environments. |
| `wordpress_theme_build_directories` | Comma-separated theme directory names from `WORDPRESS_THEME_BUILD_DIRECTORIES`; only these directories under `wp-content/themes` are built. |
| `node_version` | Node.js version used for the optional theme builds. |
| `base_directory` | Local directory to push; defaults to the repository root (`.`). |
| `destination_directory` | Directory in the WP Engine Git repository to populate; defaults to its root (`.`). |
| `exclude_list` | Comma-separated paths omitted from the push. The default excludes GitHub metadata, Git submodules, `node_modules`, and `.ddev`. |

The action validates that the triggering branch maps to a configured environment, then pushes the selected tree to that environment's WP Engine Git endpoint on its `master` branch. Deploy branches should map one-to-one to WP Engine environments. It does not infer or perform promotions from one environment to another.

## 4. Add the SSH key to WP Engine

WP Engine requires the public key to be authorized for GitPush. Follow the current [WP Engine Git version control instructions](https://wpengine.com/support/git/) for the target environment.

1. Generate a dedicated key pair without a passphrase:

   ```bash
   ssh-keygen -t ed25519 -C "<repository>-github-autodeploy" -f ~/.ssh/wpengine-autodeploy
   ```

2. Add the **public** key (`~/.ssh/wpengine-autodeploy.pub`) in the WP Engine GitPush settings for every environment the workflow must update.
3. Save the **private** key (`~/.ssh/wpengine-autodeploy`) as the repository secret `WPENGINE_SSH_PRIVATE_KEY`. Never commit it or print it in a workflow log.
4. Remove the temporary local key files when finished.

## 5. Optional: use WordPress Autopilot

WordPress Autopilot can test plugin updates on a separate WP Engine Development install and promote eligible changes through project branches. See the [WP Engine Autopilot setup guide](https://github.com/padillaco/wordpress-autopilot-updater/blob/main/WPENGINE_AUTOPILOT_SETUP.md) for its variables, secrets, and workflow configuration.

## Reusable workflow versions

Examples use `@main` for the shared workflow so projects can try the current implementation. For production, pin to a validated release tag or immutable commit SHA. If `auto-deploy` is private, allow the project repository to access its reusable workflows in the organization's GitHub Actions settings.
