---

## CI/CD workflow
_How GitHub Actions builds the code and deploys the infrastructure and Function App._

> [!IMPORTANT]
> **Overview:** The diagram shows the intended path from code to cloud: GitHub Actions builds the .NET functions, deploys Bicep and then deploys the function code.

### From code to cloud
![CI/CD lifecycle](../assets/imgs/cicd-lifecycle.png)

_The diagram predates the current code. The Logic App is not deployed, and "Function #1 / #2" correspond to `MetadataValidation` and `HeavyProcessing`._

---

### 1. Workflows

There are two workflows in `.github/workflows/`.

#### `ci-cd.yml` — "CI - Build and Test"
Restores, builds (Release), runs `dotnet test` and publishes the Functions project. It does not deploy. The test project currently only has a placeholder test.

#### `deploy-main.yml` — "CD - Infrastructure and Functions"
**Job 1: `deploy-infra`**
* Logs in to Azure with OIDC (`azure/login@v2`).
* Deploys `FinSolve.IDP.Deployment/infrastructure/main.bicep` with `parameters/main.json` to a resource group using `azure/arm-deploy@v2`.
* **Why first:** The Service Bus namespace, Cosmos DB containers and other resources must exist before the function code connects to them.

**Job 2: `deploy-functions`** (`needs: deploy-infra`)
1. Runs `dotnet publish` on the Functions project (.NET 10, isolated).
2. Deploys the output folder with `Azure/functions-action@v1`.

The deploy workflow does not run tests and does not depend on the CI workflow. There is no `what-if` step and no approval gate.

---

### 2. Security and authentication
* **OIDC:** Azure login uses GitHub's OIDC provider with `AZURE_CLIENT_ID`, `AZURE_TENANT_ID` and `AZURE_SUBSCRIPTION_ID`. No long-lived Azure credentials are stored.
* **Permissions:** Both deploy jobs set `id-token: write` and `contents: read`.

---

### 3. Triggers

**`ci-cd.yml`**
* `push` to `main` and `pull_request` targeting `main`.
* Both only when files change under `FinSolve.IDP.Application/`, `FinSolve.IDP.Domain/`, `FinSolve.IDP.Functions/`, `FinSolve.IDP.Infrastructure/` or `FinSolve.IDP.Tests/`.

**`deploy-main.yml`**
* `push` to `main`, only when files change under `FinSolve.IDP.Deployment/infrastructure/`, `FinSolve.IDP.Functions/`, `FinSolve.IDP.Application/`, `FinSolve.IDP.Domain/` or `FinSolve.IDP.Infrastructure/`.
* `pull_request` targeting `main`, **with no path filter**. This means every pull request to `main` deploys infrastructure and code to Azure before review.
* `workflow_dispatch` (manual run).

Branch protection is a repository setting in GitHub, not a workflow trigger. If it is used, it can require the CI workflow to pass before a pull request is merged; it is not defined in this repo.

> [!NOTE]
> Deploying Bicep and code from the same pipeline keeps the cloud environment in step with the repository. Next steps are listed in the README: tests that gate deploy, `what-if` on pull requests, deploy only from `main`, and approval through a GitHub environment.
