# Azure Container Apps deployment with GitHub Actions

This repository contains a starter GitHub Actions pipeline for building a container once, deploying it to Azure Container Apps (ACA), and promoting the same image through dev, test, and production.

The workflows assume:

- The application has a `Dockerfile` at the repository root.
- The default branch is named `main`.
- A shared Azure Container Registry (ACR) is used by all environments.
- Dev, test, and production are in separate Azure subscriptions.
- A Linux x64 self-hosted GitHub Actions runner is available for Azure builds and deployments.

Update the workflow runner labels, image context, branch, and Azure resource configuration to match your setup.

## Deployment model

The image is built and pushed once after a change reaches `main`. The pipeline tags it with the full Git commit SHA for easy lookup and gets its immutable ACR digest, for example:

```text
contoso.azurecr.io/my-team/my-app:0123456789abcdef0123456789abcdef01234567
contoso.azurecr.io/my-team/my-app@sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
```

The SHA tag is human-readable and useful for tracing an image to its source commit. Deployments use the digest reference (`repository@sha256:...`) instead: a tag can be moved, but a digest identifies the exact image content. Test and production do not rebuild the image.

## Workflows

| Workflow file | Trigger | Purpose |
| --- | --- | --- |
| `.github/workflows/ci.yml` | Pull request | Builds the Dockerfile on a GitHub-hosted runner without pushing an image. |
| `.github/workflows/build-deploy-dev.yml` | Push to `main` | Authenticates to Azure using OIDC, builds and pushes the image tagged with the commit SHA, records the digest in the run summary, then deploys that digest to dev. |
| `.github/workflows/deploy-container-app.yml` | Called by other workflows | Reusable deployment job. Validates that the image is in the configured ACR repository and is digest-pinned, then updates the selected Container App. |
| `.github/workflows/deploy-test.yml` | Manually dispatched | Deploys a supplied digest to test. After a successful deployment it saves the image reference as a workflow artifact. |
| `.github/workflows/deploy-prod.yml` | Manually dispatched | Takes the run ID of a successful test deployment, retrieves the digest recorded by that run, and deploys that same digest to production. |

The test workflow currently records a successful **deployment to test**; it does not run application-specific smoke or integration tests. Add those checks before the `record-tested-image` job is allowed to run. Production promotion will then be gated on both a successful test deployment and whatever test steps you add.

## GitHub configuration

### Repository variables

Add these under **Settings → Secrets and variables → Actions → Variables**:

| Variable | Example | Used for |
| --- | --- | --- |
| `ACR_NAME` | `contosoregistry` | Azure CLI registry login during the image push. Use the registry resource name, not its hostname. |
| `ACR_LOGIN_SERVER` | `contosoregistry.azurecr.io` | Registry hostname used in image references. |
| `ACR_IMAGE_NAME` | `my-team/my-app` | Repository path for this application's image in ACR. |

Use the same ACR values in all environments. `ACR_IMAGE_NAME` should match the repository path whose image the workflow builds.

### GitHub environments

Create these environments under **Settings → Environments**:

- `build`
- `dev`
- `test`
- `prod`

Add the following configuration to each environment:

| Environment | Variables | Secrets |
| --- | --- | --- |
| `build` | `AZURE_SUBSCRIPTION_ID` — subscription containing the shared ACR | `AZURE_CLIENT_ID`, `AZURE_TENANT_ID` |
| `dev` | `AZURE_SUBSCRIPTION_ID`, `AZURE_CONTAINER_APP_NAME`, `AZURE_RESOURCE_GROUP` for dev | `AZURE_CLIENT_ID`, `AZURE_TENANT_ID` |
| `test` | `AZURE_SUBSCRIPTION_ID`, `AZURE_CONTAINER_APP_NAME`, `AZURE_RESOURCE_GROUP` for test | `AZURE_CLIENT_ID`, `AZURE_TENANT_ID` |
| `prod` | `AZURE_SUBSCRIPTION_ID`, `AZURE_CONTAINER_APP_NAME`, `AZURE_RESOURCE_GROUP` for production | `AZURE_CLIENT_ID`, `AZURE_TENANT_ID` |

The client ID and tenant ID are passed to `azure/login`; the workflows use OpenID Connect federation rather than a stored Azure client secret. The build identity may be the same identity in multiple environments or a separate identity per environment.

For `test` and especially `prod`, configure required reviewers and restrict deployments to the intended branch (normally `main`). Also require the `CI` check in branch protection so a commit cannot be merged before its PR build succeeds.

## Azure setup

### Configure OIDC federation

For each Azure identity used by GitHub Actions, create a federated identity credential for this repository and the corresponding GitHub environment. The subject for an environment-based credential has this form:

```text
repo:OWNER/REPOSITORY:environment:ENVIRONMENT
```

Use the GitHub Actions OIDC issuer and the Azure token-exchange audience (`api://AzureADTokenExchange`). Replace the owner, repository, and environment values with yours. Do not add a client secret to the workflow.

### Grant least-privilege access

- The `build` identity needs permission to push images to the shared ACR (typically `AcrPush`).
- The `dev`, `test`, and `prod` deployment identities need permission to update their respective Container Apps. Scope access to the relevant resource groups or apps; use a custom role where practical instead of broad subscription-wide access.
- Each Container App must be configured to pull from the shared ACR. Grant its system-assigned or user-assigned managed identity read access to the image repository in ACR (commonly `AcrPull`; the required role can differ when ACR uses repository-level ABAC permissions).

The deployment workflow updates the app's image only. It does not configure the app's registry credentials or managed identity. Set up that pull configuration once before using the workflows, and verify that each app can pull the image across subscription boundaries.

### Prepare the self-hosted runner

The `build-deploy-dev.yml` and reusable deployment workflow use these runner labels:

```yaml
runs-on: [self-hosted, linux, x64]
```

The runner needs Docker with Buildx support, Azure CLI, network access to GitHub and Azure, and permission to run the Docker build. The Azure CLI Container Apps commands must be available to `az containerapp update`. Change the labels if your runner uses different labels; the CI workflow intentionally uses `ubuntu-latest` so untrusted pull-request code does not execute on the self-hosted machine.

Treat self-hosted runners as privileged infrastructure. Keep them isolated, avoid running untrusted PR code on them, and limit which repositories and workflows can use them.

## Operating the pipeline

### Build and deploy to dev

1. Open a pull request. The `CI` workflow checks that the Docker image builds.
2. Merge the pull request to `main`.
3. The **Build and deploy to dev** workflow pushes the image and deploys it to dev.
4. Open that workflow run and copy the full `Immutable reference` from its summary. It should look like `contosoregistry.azurecr.io/my-team/my-app@sha256:...`.

### Deploy to test

1. In GitHub, open **Actions → Deploy to test → Run workflow**.
2. Paste the full immutable image reference from the build run summary into `image_ref`.
3. After the deployment and any added test checks succeed, the workflow saves the tested image reference as the `tested-image` artifact for 90 days. The run summary also shows the image reference.

### Promote that test run to production

1. Copy the run ID from the successful **Deploy to test** workflow run URL (the numeric part after `/actions/runs/`).
2. Open **Actions → Deploy to production → Run workflow** and enter that value as `test_run_id`.
3. The workflow verifies the run was a successful `Deploy to test` run, retrieves its artifact, and deploys the recorded digest to production. GitHub environment protection rules can require approval before the production deployment proceeds.

This promotion flow prevents a new image build between test and production. Keep the successful test run and its artifact until production is deployed; artifacts expire after 90 days.

## Customization and operational notes

- **Application tests:** Add language-specific unit, integration, and smoke tests to CI and the test deployment workflow. The current CI job only checks that the Dockerfile can be built.
- **Docker build:** The sample uses the repository root as the build context and the default `Dockerfile` path. Set `file`, `context`, build arguments, or build secrets in `build-push-action` if your app needs them. Never pass long-lived credentials as ordinary build arguments.
- **Runner labels:** Change the labels in the build and reusable deployment workflows if your self-hosted runner is not Linux x64. Keep PR builds on an isolated hosted runner unless self-hosted PR execution is explicitly safe for your repository.
- **Registry retention:** Ensure ACR cleanup policies do not remove image manifests that are still eligible for promotion or rollback. The digest is immutable, but it can no longer be pulled if the registry deletes the image.
- **Tag policy:** The commit-SHA tag is for readability; the workflows deploy by digest. Consider enabling ACR tag immutability for the SHA tags as an additional safeguard.
- **Rollback:** Deploy a previously recorded image digest through the test-to-production process, or extend the production workflow with an explicitly controlled rollback path. Do not rebuild an old commit to roll back.
- **Multiple apps:** Use separate image names or additional workflow inputs/jobs if one image should deploy to multiple Container Apps.
- **Pinned actions:** The examples use major-version action references (such as `@v4`). Review and update action versions periodically; organizations with stricter supply-chain requirements can pin actions to verified commit SHAs.
