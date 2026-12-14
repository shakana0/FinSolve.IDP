<p align="center">
  <h1 align="center">FinSolve IDP</h1>
  <p align="center">
    <strong>Serverless, event-driven document pipeline on Azure</strong>
  </p>
  <p align="center">
    Uploaded documents are validated, processed in a chain of Azure Functions connected by Service Bus, and the results are stored in Cosmos DB.
  </p>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Azure-Cloud--Native-0089D6?logo=microsoftazure" alt="Azure">
  <img src="https://img.shields.io/badge/Infrastructure-Bicep%20(IaC)-B15DA1" alt="Bicep">
  <img src="https://img.shields.io/badge/Architecture-Event--Driven-orange" alt="Event-Driven">
</p>

<p align="center">
  <a href="docs/REQUIREMENTS.md">Requirements</a> |
  <a href="docs/ARCHITECTURE.md">Architecture</a> |
  <a href="docs/INFRASTRUCTURE.md">Infrastructure</a> |
  <a href="docs/WORKFLOW.md">Workflow</a> |
  <a href="docs/STRATEGY.md">FinOps & risks</a>
</p>

---

## What it does

1. A file is uploaded to the `documents` blob container.
2. Event Grid sends the `BlobCreated` event to the `MetadataValidation` function, which checks the file type, reads the text, checks for duplicates and publishes a message to the Service Bus topic `idp-documents`.
3. Four Service Bus–triggered functions run in sequence, each one on its own topic subscription:
   `HeavyProcessing` → `SummaryGenerator` → `PdfGenerator` → `FinalizationFunction`.
4. The final status is written to Cosmos DB (`documentStatus`). Messages that fail 5 times are dead-lettered and saved to the `deadLetters` container by the DLQ handlers.

Supported file types: **PDF, TXT, CSV, DOCX**. `.json` is recognised but rejected (no reader implemented yet).

The processing steps are deliberately simple today: no AI or Document Intelligence is used. `HeavyProcessing` records basic facts (file size), and the summary is a template string. The project focuses on the pipeline, not on the extraction.

---

## Targets

No load tests or measurements are checked into this repo, so these are targets, not results.

| Metric | Target |
| :--- | :--- |
| **End-to-end time per document** | < 10 seconds (target) |
| **Cost per 1,000 documents** | < 2 SEK (target) |
| **Volume** | 0 – 10,000 documents per day without manual scaling (target) |
| **Availability** | 24/7 on serverless consumption plans |

---

## The event-driven pipeline

<p align="center">
  <img src="./assets/imgs/architecture-overview.png" width="800" alt="Architecture of the event-driven pipeline" />
</p>

_The diagram shows the original design. The Logic App and the "Function #1 / #2" names are not in the current code; see [Architecture](docs/ARCHITECTURE.md) for the functions as implemented._

---

## Core principles

### 1. Event-driven orchestration
**Azure Service Bus** sits between the processing steps. One topic (`idp-documents`) carries all messages, and each subscription uses a SQL filter on the message label to pick out its step. Spikes are queued instead of hitting downstream services at once.

### 2. Identity-first infrastructure (Bicep)
All Azure resources are defined in **Bicep** modules (storage, Event Grid, Service Bus, Cosmos DB, Key Vault, Application Insights, Function App).
- **Managed identity:** The Function App has a system-assigned managed identity. Blob Storage, Service Bus, Cosmos DB, Key Vault and the host storage (`AzureWebJobsStorage__accountName` + `__credential=managedidentity`) are accessed without connection strings or keys.
- **Exceptions:** Application Insights is configured with `APPLICATIONINSIGHTS_CONNECTION_STRING`. No content share settings (`WEBSITE_CONTENTAZUREFILECONNECTIONSTRING` / `WEBSITE_CONTENTSHARE`) are defined in Bicep. Locally, `AzureWebJobsStorage` uses the Azurite connection string `UseDevelopmentStorage=true`.
- **Role assignments are not in Bicep yet:** the identity's permissions on Storage, Service Bus, Cosmos DB and Key Vault must be granted outside the templates (see Known limitations).

### 3. CI/CD
Two **GitHub Actions** workflows: `ci-cd.yml` builds and runs tests, `deploy-main.yml` deploys Bicep and then the Function App.
- **OIDC:** Azure login uses OpenID Connect, so no long-lived Azure credentials are stored in GitHub.
- Triggers are described exactly in [Workflow](docs/WORKFLOW.md).

---

## Decisions & trade-offs

- **Event Grid instead of a polling BlobTrigger.** The classic BlobTrigger finds new blobs by scanning the container, which can add noticeable delay on a consumption plan and can miss or delay blobs under load. Event Grid pushes a `BlobCreated` event as soon as the blob is written, filtered to the `documents` container, so latency is lower and delivery is retried by Event Grid.
- **One topic with SQL filters instead of several queues.** All steps publish to `idp-documents` and set a label (`MetadataValidated`, `ProcessingCompleted`, `SummaryCreated`, `PdfGenerated`). Each subscription filters on `sys.Label`. Adding a step means adding a subscription, not a new queue and new sender code. Trade-off: it requires the Standard tier of Service Bus, and routing depends on the label being set correctly.
- **Cosmos DB serverless.** No provisioned RU/s, so cost follows usage and is close to zero when idle. Trade-off: serverless has per-container storage and throughput limits and runs in a single region, which is acceptable at the target volume.
- **Logic Apps for notifications instead of code (planned).** Email/Teams notifications are meant to be a Logic App so they can change without redeploying the functions. This is not implemented yet: there is no Logic App in Bicep or in the code.

---

## Known limitations & next steps

- **Idempotency has a race condition.** The duplicate check reads Cosmos DB and then writes (`ExistsAsync` → `SaveAsync`). Two events for the same blob arriving at the same time can both pass. The hash is SHA-256 of `FileName-BlobPath`, not of the file content, so the same file under a new name is not detected, and a changed file at the same path is treated as a duplicate.
  _Next step:_ hash the content, use the hash as the Cosmos DB `id` in a container partitioned on it and rely on `CreateItemAsync` failing with a conflict, and enable Service Bus duplicate detection with the hash as `MessageId`.
- **Hosting plan.** The Function App runs on the Consumption plan (`Y1` / `Dynamic`, `kind: functionapp`, i.e. Windows). Linux Consumption is retired on 30 September 2028, and new features land in Flex Consumption.
  _Next step:_ move to Flex Consumption, which also supports managed identity for deployment storage.
- **Tests in the pipeline.** The CI workflow runs `dotnet test`, but the test project only contains a placeholder test. The deploy workflow does not run tests at all.
  _Next step:_ unit tests for validation, hashing and routing, and make deploy depend on CI.
- **No what-if or approval before deploy.** Bicep is deployed directly, and `deploy-main.yml` also runs on pull requests to `main`.
  _Next step:_ run `az deployment group what-if` on pull requests, deploy only from `main`, and require approval through a GitHub environment.
- **Networking.** All services use public endpoints.
  _Next step:_ VNet integration and private endpoints for Storage, Service Bus, Cosmos DB and Key Vault.
- **RBAC in Bicep.** No role assignments are defined, and Key Vault uses the access-policy model with an empty policy list.
  _Next step:_ add role assignments for the managed identity and set `enableRbacAuthorization: true` on Key Vault.
- **Correlation ID (NFR-6) is not implemented.** The `documentId` is passed in the message body and written to logs and DLQ records, but no correlation ID is set on Service Bus messages, and dependency tracking is turned off in `Program.cs`.
- **Ingestion failures are not dead-lettered.** Only the Service Bus subscriptions have DLQs. If `MetadataValidation` fails (e.g. unsupported file type), Event Grid retries, but no dead-letter destination is configured.
- **Output is written to the input container.** `PdfGenerator` uploads `<documentId>.pdf` to the `documents` container, which Event Grid watches, so generated files trigger `MetadataValidation` again. The generated file is also plain text with a `.pdf` name; the QuestPDF generator is registered but not used.
- **Notifications (FR-6)** are not implemented (see Logic Apps above).

---

## Getting started

### Prerequisites
* **Azure CLI** & **Bicep CLI**
* **.NET 10 SDK** (isolated worker)
* **Azure Functions Core Tools** (for local debugging)
* **Azurite** (local storage emulator)

### 1. Infrastructure deployment
Deploy the Azure resources with the Bicep template and the parameter file used by the pipeline:
```bash
az deployment group create \
  --resource-group <your-rg-name> \
  --template-file ./FinSolve.IDP.Deployment/infrastructure/main.bicep \
  --parameters ./FinSolve.IDP.Deployment/infrastructure/parameters/main.json
```
The template takes `prefix`, `environment` and `location`. Role assignments for the Function App's managed identity are not part of the template and must be added separately.

### 2. Local configuration
`FinSolve.IDP.Functions/local.settings.json` needs these values (the app throws on startup if one is missing):

```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "dotnet-isolated",
    "KeyVaultUri": "https://<your-vault>.vault.azure.net/",
    "StorageAccountName": "<your-storage-account>",
    "CosmosDbAccountEndpoint": "https://<your-cosmos>.documents.azure.com:443/",
    "Cosmos__Database": "idp-db",
    "Cosmos__StatusContainer": "documentStatus",
    "Cosmos__ResultContainer": "processingResults",
    "Cosmos__DlqContainer": "deadLetters",
    "BlobStorage__ContainerName": "documents",
    "ServiceBusConnection__fullyQualifiedNamespace": "<your-bus>.servicebus.windows.net"
  }
}
```
Azure services are reached with `DefaultAzureCredential`, so sign in with `az login` and make sure your account has data-plane roles on the resources.

### 3. Run the application
```bash
cd FinSolve.IDP.Functions
func start
```

---

## Documentation

| Area | Focus | Documentation |
| :--- | :--- | :--- |
| **Requirements** | FR/NFR, targets, implementation status. | [Requirements](docs/REQUIREMENTS.md) |
| **Architecture** | Functions, messaging, idempotency, failure path. | [Architecture](docs/ARCHITECTURE.md) |
| **Infrastructure** | Bicep modules and configuration. | [Infrastructure](docs/INFRASTRUCTURE.md) |
| **DevOps** | GitHub Actions workflows, triggers, OIDC. | [Workflow](docs/WORKFLOW.md) |
| **FinOps & risks** | Consumption tiers, cost levers, risks. | [FinOps & risks](docs/STRATEGY.md) |

---

## FinOps: consumption first

Every compute and data service uses a consumption or serverless tier, so cost follows the workload. Service Bus Standard has a fixed base charge.

- **Azure Functions (Y1):** scales to zero when idle.
- **Cosmos DB serverless:** no provisioned RU/s; pay per operation.
- **Application Insights:** 5% sampling (`host.json` and `Program.cs`) to limit ingestion cost.

> [!NOTE]
> Retries and dead-lettering were designed in from the start (NFR-5): every Service Bus subscription has `maxDeliveryCount: 5`, and dead-lettered messages are saved to Cosmos DB for review. The ingestion step (Event Grid) does not have a dead-letter destination yet.
