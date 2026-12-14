---

## Technical architecture

_Component responsibilities, the reasoning behind them ("Why"), and how the pipeline behaves as implemented._

> [!TIP]
> **System visualization:** The diagram shows the original design of the pipeline: ingestion, orchestration and processing.

### Event-driven document pipeline
![Architecture Diagram](../assets/imgs/fr.png)

_The diagram predates the current code. "Function #1 / #2 / #5" correspond to `MetadataValidation`, `HeavyProcessing` and the DLQ handlers below. The Logic App is not implemented._

---

### 1. Ingestion

**Azure Event Grid (push model)**
* **Responsibility:** A system topic on the storage account sends `Microsoft.Storage.BlobCreated` events for blobs under `/blobServices/default/containers/documents/blobs/` to the `MetadataValidation` function.
* **Why:** The classic BlobTrigger discovers blobs by polling the container, which adds latency on a consumption plan and is less reliable under load. Event Grid pushes the event when the blob is written and retries delivery.

**`MetadataValidation` (Event Grid trigger)**
* **Responsibility:**
  1. Detects the file type from the extension. Supported: **PDF, TXT, CSV, DOCX**. `.json` is recognised but rejected because no reader is implemented; other extensions are rejected.
  2. Reads the file as text and rejects empty documents. The first line is used as the title.
  3. Computes a SHA-256 hash of `FileName-BlobPath` and checks the `documentStatus` container. If the hash exists, processing stops.
  4. Stores the hash and publishes a message with the label `MetadataValidated` to the `idp-documents` topic.
* **Why:** Checking for duplicates before any downstream step avoids paying for the same work twice.
* **Limits:** No file size check exists in the code. The hash covers name and path, not content, and the check-then-write is not atomic (see README, Known limitations).

---

### 2. Orchestration and messaging

**Azure Service Bus (load leveller)**
* **Responsibility:** One topic, `idp-documents`, with four subscriptions. Each subscription replaces the `$Default` rule with a SQL filter on `sys.Label`:

| Subscription | Filter (`sys.Label`) | Consumed by |
| :--- | :--- | :--- |
| `metadata-validated` | `MetadataValidated` | `HeavyProcessing` |
| `processing-completed` | `ProcessingCompleted` | `SummaryGenerator` |
| `summary-created` | `SummaryCreated` | `PdfGenerator` |
| `pdf-generated` | `PdfGenerated` | `FinalizationFunction` |

* **Why:** Messages are buffered, so a burst of uploads is processed at the rate the functions can handle instead of all at once. A single topic with filters keeps routing in configuration rather than in many queues.

---

### 3. Processing and persistence

**`HeavyProcessing`** (`metadata-validated`)
* Downloads the blob, creates a processing result (category `Unknown`, file size as the only item), saves it to `processingResults` and publishes `ProcessingCompleted`.
* **Why:** Separating processing from validation means the processing logic can change without touching ingestion. No AI or Document Intelligence is used today.

**`SummaryGenerator`** (`processing-completed`)
* Reads the processing result, builds a template summary, saves it and publishes `SummaryCreated`.

**`PdfGenerator`** (`summary-created`)
* Writes `<documentId>.pdf` to the `documents` container and publishes `PdfGenerated`. The file content is UTF-8 text; the QuestPDF generator in the Infrastructure project is registered but not called. Because the output lands in the watched container, it triggers `MetadataValidation` again.

**`FinalizationFunction`** (`pdf-generated`)
* Writes the final record (status `Completed`, PDF path, category, items, summary) to `documentStatus`.

**Cosmos DB (NoSQL API, serverless)**
* **Containers:** `processingResults` (partition key `/documentId`), `documentStatus` (`/documentId`, also holds the idempotency hashes) and `deadLetters` (`/messageId`).
* **Why:** Serverless has no provisioned throughput, so cost follows usage. Session consistency is used.

---

### 4. Failure path and utilities

**DLQ handlers** (class `GlobalDlqHandler`)
* **Responsibility:** Four functions, `MetadataDlqHandler`, `HeavyProcessingDlqHandler`, `SummaryDlqHandler` and `PdfDlqHandler`, listen on the dead-letter queue of `metadata-validated`, `processing-completed`, `summary-created` and `pdf-generated` respectively. A message is dead-lettered after 5 failed deliveries or when it expires.
* **What they do:** Try to read the `documentId` from the message, log the dead-letter reason and description, and save a record to the `deadLetters` container.
* **Why:** This shows why a document failed and keeps the original message body for manual review or replay. The handlers do not send notifications.
* **Note:** The function names follow the original design. `HeavyProcessingDlqHandler` reads the `processing-completed` DLQ, which belongs to `SummaryGenerator`.

**`HealthCheck`** (HTTP GET `/api/health`, anonymous)
* Checks access to Cosmos DB, Blob Storage, Service Bus and Key Vault (secret `health-check-secret`) and returns a status per service.

**Logic Apps (planned, not implemented)**
* **Intent:** Send email/Teams notifications on completion or failure, with the workflow kept outside the function code.
* **Status:** There is no Logic App in Bicep or in the code.

> [!NOTE]
> The services are chosen so that most cost occurs only while documents are being processed. Service Bus Standard has a fixed base charge.
