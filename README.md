# Auto-Deploy to Pantheon or WP Engine

This repository contains reusable GitHub workflows and actions that deploy repository code to Pantheon development/Multidev environments, promote code between Pantheon environments, and push code to WP Engine Git environments. The shared shell script that pushes code to a remote repository is [push-to-remote-repo/run.sh](./push-to-remote-repo/run.sh).

Project repositories can use workflow templates with branch triggers, repository variables, secrets, and optional Node build settings. Both providers use `WORDPRESS_THEME_BUILD_DIRECTORIES` to list only theme directory names that need asset builds; the shared workflows resolve them under `wp-content/themes`. Pantheon uses Terminus, validates Multidev targets, and waits for code syncs. WP Engine uses GitPush: the reusable workflow routes a source branch to its configured WP Engine Git environment and completes when the push is accepted; it does not promote code or poll a separate WP Engine sync. Autopilot-specific update eligibility and branch advancement live in [wordpress-autopilot-updater](https://github.com/padillaco/wordpress-autopilot-updater).

## Pantheon reusable workflows

- [`pantheon-deploy.yml`](./.github/workflows/pantheon-deploy.yml) deploys a project commit to Dev or a Multidev and waits for Pantheon code sync.
- [`pantheon-multidev.yml`](./.github/workflows/pantheon-multidev.yml) creates/deletes a Multidev; on creation, it deploys the project commit and waits for sync.
- [`pantheon-promote-code.yml`](./.github/workflows/pantheon-promote-code.yml) waits for the preceding project workflow, then promotes Multidev→Dev, Dev→Test, or Test→Live and waits for the resulting sync.

See [Pantheon Workflow Setup](./PANTHEON_SETUP.md) for repository-variable/secrets setup and the minimal caller templates.

## WP Engine reusable workflow

- [`wpengine-deploy.yml`](./.github/workflows/wpengine-deploy.yml) optionally builds theme assets, routes a project branch to its configured WP Engine Git environment, and completes when the Git push succeeds.

See [WP Engine Setup](./WPENGINE_SETUP.md) for the repository variables, SSH secret, and minimal caller template.

## Setup Guides

- [Pantheon Setup](./PANTHEON_SETUP.md)
- [WP Engine Setup](./WPENGINE_SETUP.md)

## WP Engine deployment completion

Use the [`wpengine-deploy.yml`](./.github/workflows/wpengine-deploy.yml) reusable workflow from a caller triggered by pushes to the configured development, staging, production, and optional Autopilot branches. It builds theme assets when configured, routes the source branch to the matching WP Engine Git environment, and invokes the shared push script. Successful completion means the code push completed; unlike Pantheon, there is no promotion or code-sync wait step.

For plugin Autopilot updates on a WP Engine-connected branch, see the [WP Engine Autopilot workflow and setup guide](https://github.com/padillaco/wordpress-autopilot-updater/blob/main/WPENGINE_AUTOPILOT_SETUP.md). That workflow waits for the project's WP Engine Git-push workflow by commit SHA.
