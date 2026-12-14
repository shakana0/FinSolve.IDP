---

## Infrastructure as code

_The Bicep modules in `FinSolve.IDP.Deployment/infrastructure/` that provision the FinSolve IDP resources._

> [!TIP]
> **IaC approach:** `main.bicep` wires seven modules together, and the same template and parameter file (`parameters/main.json`) are used by the pipeline. Defining everything in Bicep keeps environments reproducible and reduces configuration drift. Role assignments are the main gap (see the end of this document).

### Resource dependency and module graph
![IaC Resource Map](../assets/imgs/iac.png)

---

### 1. Compute (`functionapp.bicep`)
* **Plan:** Consumption, SKU `Y1` / tier `Dynamic`. The site has `kind: functionapp` without `reserved: true`, so it is a Windows Consumption app.
* **Identity:** System-assigned managed identity. The app settings point at resources by name or endpoint instead of connection strings:
  * `AzureWebJobsStorage__accountName` + `AzureWebJobsStorage__credential = managedidentity`
  * `ServiceBusConnection__fullyQualifiedNamespace`
  * `CosmosDbAccountEndpoint`, `Cosmos__Database`, `Cosmos__*Container`
  * `StorageAccountName`, `KeyVaultUri`
* **Exceptions:** `APPLICATIONINSIGHTS_CONNECTION_STRING` is set as an app setting. No content share settings (`WEBSITE_CONTENTAZUREFILECONNECTIONSTRING`, `WEBSITE_CONTENTSHARE`) are defined.
* **Runtime:** Functions v4 (`~4`), `dotnet-isolated`.

---

### 2. Messaging (`servicebus.bicep`)
* **Namespace:** Standard tier.
* **Topic-based routing:** One topic, `idp-documents`, with four subscriptions (`metadata-validated`, `processing-completed`, `summary-created`, `pdf-generated`). Each replaces the `$Default` rule with `1=0` and adds a SQL filter such as `sys.Label = 'MetadataValidated'`.
* **Resiliency:** Every subscription has `maxDeliveryCount: 5` and `deadLetteringOnMessageExpiration: true`. Duplicate detection is not enabled.

---

### 3. Data persistence (`cosmos.bicep`)
* **Account:** NoSQL API with the `EnableServerless` capability, single region, session consistency.
* **Database:** `idp-db` with three containers: `processingResults` (`/documentId`), `documentStatus` (`/documentId`) and `deadLetters` (`/messageId`).

---

### 4. Ingestion and eventing (`eventgrid.bicep`)
* **System topic:** `idp-blob-uploads` on the storage account (`Microsoft.Storage.StorageAccounts`).
* **Subscription:** `idp-metadata-sub` delivers to the `MetadataValidation` function, filtered to `Microsoft.Storage.BlobCreated` and subjects beginning with `/blobServices/default/containers/documents/blobs/`.
* **Not configured:** dead-letter destination and custom retry policy (defaults apply).

---

### 5. Storage (`storage.bicep`)
* **Account:** StorageV2, Standard_LRS, Hot access tier.
* **Hardening:** `minimumTlsVersion: TLS1_2` and `allowBlobPublicAccess: false`; the `documents` container has public access `None`.

---

### 6. Secrets (`keyvault.bicep`)
* **Protection:** `enableSoftDelete` and `enablePurgeProtection` are on.
* **Access model:** `enableRbacAuthorization` is not set, so the vault uses access policies, and the policy list is empty. The Function App cannot read secrets until access is granted. Today Key Vault is only used by the health check.

---

### 7. Observability (`appinsights.bicep`)
* **Resource:** Application Insights, `kind: web`, not linked to a Log Analytics workspace.
* **Telemetry:** 5% sampling is configured in `host.json` and in `Program.cs`. Dependency tracking is turned off in `Program.cs`.

> [!NOTE]
> **Role assignments are missing.** The Bicep files contain no `roleAssignments`, so the managed identity gets no data-plane roles on Storage, Service Bus, Cosmos DB or Key Vault from the templates. Least privilege is the intent, but it has to be added to Bicep (see README, Known limitations).
