# Gitflow deployment to Azure Container Apps

This repository contains GitHub Actions workflows for deploying an application to Azure Container Apps (ACA) using Gitflow:

```text
pull request -> CI image build (no push)
develop      -> build dev image -> deploy to dev
release/vX   -> build release image -> deploy to test -> run release tests
main + vX tag -> verify successful tests -> promote the same digest to production
```

The workflows assume:

- A root-level `Dockerfile` and the repository root as the Docker build context.
- Branches named `develop`, `main`, and `release/v*` (for example `release/v1.2.3`).
- Version tags named `v*` (for example `v1.2.3`), created on the release merge commit in `main`.
- Release branches are merged into `main` using a two-parent merge commit, with the release branch as the second parent.
- A shared ACR and separate Azure subscriptions for dev, test, and production.
- A Linux x64 self-hosted GitHub Actions runner for build and deployment jobs.

Adjust the branch/tag patterns, runner labels, Docker build settings, and Azure values if your repository differs.

## How image promotion works

Dev and release candidates are built independently from their branch commits and pushed to the same configured ACR repository with distinct readable tags:

```text
contoso.azurecr.io/my-team/my-app:dev-<full-commit-sha>
contoso.azurecr.io/my-team/my-app:release-<full-commit-sha>
```

Each build also captures the digest returned by ACR. Deployments use the immutable reference:

```text
contoso.azurecr.io/my-team/my-app@sha256:<64-character-digest>
```

The tag makes an image easy to find and associate with a branch and commit. The digest identifies the exact image content and is what the workflows deploy. Production does not rebuild the image.

For production, the `vX.Y.Z` tag must point to a merge commit on `main`. The production workflow matches that merge commit's second parent to the successful test workflow run for `release/vX.Y.Z`, downloads the digest recorded by that run, and deploys it. This relies on the documented Gitflow naming and merge-commit convention.

## Workflows

| Workflow file | Trigger | Behavior |
| --- | --- | --- |
| `.github/workflows/ci.yml` | Pull request | Builds the Dockerfile on a GitHub-hosted runner without pushing an image. |
| `.github/workflows/build-deploy-dev.yml` | Push to `develop` | Builds and pushes a `dev-<sha>` image, captures its digest, and deploys that digest to dev. |
| `.github/workflows/deploy-test.yml` | Push to `release/v*` | Builds and pushes a `release-<sha>` image, deploys its digest to test, then runs the required release-test gate. On success, records the digest and source commit in a workflow artifact. |
| `.github/workflows/deploy-prod.yml` | Push of a `v*` tag | Verifies the tag is on `main`, finds the successful test run for the release merge parent, downloads its image reference, and deploys that digest to production. |
| `.github/workflows/deploy-container-app.yml` | Called by the other workflows | Reusable digest-pinned deployment job. Validates the configured ACR repository and updates the selected Container App. |

### Release tests are deliberately fail-closed

There is no application test command configured in this repository yet. The `Configure release candidate tests (required)` step in `deploy-test.yml` intentionally fails. Replace that step with the real release test command(s) before expecting a successful test workflow or production promotion. The metadata artifact is created only after the test step succeeds; a successful deployment to test alone is not treated as passing tests.

## GitHub configuration

### Repository variables

Add these under **Settings → Secrets and variables → Actions → Variables**:

| Variable | Example | Purpose |
| --- | --- | --- |
| `ACR_NAME` | `contosoregistry` | Azure CLI registry resource name used for login; do not include the hostname suffix. |
| `ACR_LOGIN_SERVER` | `contosoregistry.azurecr.io` | Registry hostname used in image references. |
| `ACR_IMAGE_NAME` | `my-team/my-app` | ACR repository path for this application. |

These values are shared by all environments. Both dev and release images use this repository but different tags.

### GitHub environments

Create these environments under **Settings → Environments**:

| Environment | Variables | Secrets | Allowed deployment refs |
| --- | --- | --- | --- |
| `build` | `AZURE_SUBSCRIPTION_ID` for the subscription containing ACR | `AZURE_CLIENT_ID`, `AZURE_TENANT_ID` | `develop` and `release/v*` |
| `dev` | `AZURE_SUBSCRIPTION_ID`, `AZURE_CONTAINER_APP_NAME`, `AZURE_RESOURCE_GROUP` for dev | `AZURE_CLIENT_ID`, `AZURE_TENANT_ID` | `develop` |
| `test` | `AZURE_SUBSCRIPTION_ID`, `AZURE_CONTAINER_APP_NAME`, `AZURE_RESOURCE_GROUP` for test | `AZURE_CLIENT_ID`, `AZURE_TENANT_ID` | `release/v*` |
| `prod` | `AZURE_SUBSCRIPTION_ID`, `AZURE_CONTAINER_APP_NAME`, `AZURE_RESOURCE_GROUP` for production | `AZURE_CLIENT_ID`, `AZURE_TENANT_ID` | Version tags such as `v*` |

Configure required reviewers for the `prod` environment. Protect `main`, `develop`, and release branches with appropriate review and status-check rules. Require the `CI` check before merging pull requests. Restrict who can create `v*` tags.

The workflow uses OpenID Connect (OIDC) via `azure/login`; it does not use a stored Azure client secret. Configure an Azure federated identity credential for each environment identity. An environment-based subject has this form:

```text
repo:OWNER/REPOSITORY:environment:ENVIRONMENT
```

Use the GitHub Actions OIDC issuer and Azure token-exchange audience `api://AzureADTokenExchange`. Replace the owner, repository, and environment values. Client ID and tenant ID are supplied to the action as GitHub environment secrets, although neither value is itself a client secret.

## Azure setup

### Permissions and registry pull access

- The `build` identity needs permission to push images to the shared ACR (typically `AcrPush`).
- The `dev`, `test`, and `prod` identities need permission to update their respective Container Apps. Scope access to the relevant resources or resource groups and use a custom role where practical.
- Each Container App must be configured to pull from ACR using its system-assigned or user-assigned managed identity. Grant that identity read access to the image repository (commonly `AcrPull`; the required role can differ when ACR uses repository-level ABAC permissions).

The reusable deployment workflow changes the app's image only; it does not configure registry authentication or managed identities. Configure ACR pull access once for each app, and verify cross-subscription image pulls before using the pipeline.

### Self-hosted runner

The build and deployment workflows use:

```yaml
runs-on: [self-hosted, linux, x64]
```

The runner needs Docker with Buildx support, Azure CLI with the Container Apps commands available, network access to GitHub and Azure, and permission to run Docker builds. Update the labels if your runner uses different labels.

The pull-request CI workflow intentionally runs on `ubuntu-latest` so untrusted PR code does not execute on the self-hosted machine. Treat self-hosted runners as privileged infrastructure: isolate them, restrict repository access, and avoid running untrusted changes on them.

## Operating the pipeline

### Develop to dev

1. Merge changes into `develop`.
2. The **Build and deploy to dev** workflow builds the commit, pushes a `dev-<sha>` tag, and deploys the resulting digest to dev.
3. The workflow summary records the commit, readable tag, and immutable image reference.

### Release branch to test

1. Create or update a branch named `release/vX.Y.Z`, such as `release/v1.2.3`.
2. Each push builds and pushes a release image and deploys its digest to test.
3. Configure the fail-closed test step with the actual tests. After tests pass, the run stores `image-ref.txt` and `source-sha.txt` in the `tested-image` artifact for 90 days.

Until that test step is replaced, the workflow will fail after deployment and will not produce the artifact required for production promotion.

### Merge and promote to production

1. Merge `release/vX.Y.Z` into `main` using a merge commit. The second parent must be the exact release commit that passed the test workflow.
2. Create and push a version tag `vX.Y.Z` on that merge commit.
3. The **Promote tested release to production** workflow verifies that the tagged commit is on `main`, finds a successful test run for the matching release commit, and deploys its recorded image digest. The `prod` environment can pause for required reviewer approval.
4. Keep the successful test workflow run and artifact until promotion is complete; the artifact expires after 90 days.

The version tag and release branch must match: tag `v1.2.3` corresponds to branch `release/v1.2.3`. The workflow deliberately fails if it cannot prove the tagged merge and successful test run refer to the same release commit.

## Customization and operational notes

- **Test commands:** Replace the fail-closed test step with your actual unit, integration, or smoke test commands. If tests run against the deployed ACA, ensure the self-hosted runner can reach the test app. Keep artifact creation after all required test gates.
- **CI checks:** The current PR workflow only verifies that the Dockerfile builds; it does not run language-specific tests or linting. Add those checks to `ci.yml`.
- **Docker build:** The sample uses the repository root and default `Dockerfile`. Configure `file`, `context`, build arguments, or build secrets in `build-push-action` if needed. Do not pass long-lived credentials as ordinary build arguments.
- **Branch and tag conventions:** If the branch or tag patterns change, update both workflow triggers and the production release matching logic.
- **Merge strategy:** Production resolution depends on a two-parent merge commit with the release commit as its second parent. Do not squash or rebase the release merge unless the matching logic is changed as well.
- **Registry retention:** Ensure ACR cleanup policies do not delete images that remain eligible for promotion or rollback. A digest is immutable, but it cannot be pulled after the registry deletes its manifest.
- **Tag policy:** The commit-based ACR tags are for traceability; deployments use digests. Consider enabling ACR tag immutability as an additional safeguard.
- **Rollback:** Promote a previously tested digest through an explicitly controlled rollback process. Do not rebuild an old commit to roll back.
- **Multiple apps:** Use separate image repositories or additional deployment inputs/jobs if the same source should deploy to multiple Container Apps.
- **Action versions:** Workflow examples use major-version action references such as `@v4`. Review and update versions periodically; stricter supply-chain policies may require pinning actions to verified commit SHAs.
