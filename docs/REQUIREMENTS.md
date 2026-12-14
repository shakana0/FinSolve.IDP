---

## Requirement specification: FinSolve IDP

_Functional and non-functional requirements for the FinSolve event-driven document pipeline, with the current implementation status of each._

### 1. Business context and goal
Manual handling of financial documents is slow, error-prone and expensive. The goal of **FinSolve IDP** is an automated, cloud-native pipeline that validates uploaded documents, processes them and records the result with minimal human intervention.

#### Targets
No load tests or measurements are checked into the repo, so these are targets.
* **Latency:** End-to-end processing in under 10 seconds per standard document (target).
* **Cost:** Less than 2 SEK per 1,000 documents (target).
* **Integrity:** Every accepted document either completes or ends up in a dead-letter record; duplicates are skipped (target).

---

### 2. Functional requirements (FR)

| ID | Requirement | Description | Status |
| :--- | :--- | :--- | :--- |
| **FR-1** | **Automated ingestion** | A processing workflow starts automatically when a file is uploaded to the `documents` blob container. | Implemented (Event Grid → `MetadataValidation`) |
| **FR-2** | **Metadata validation** | Each document is validated for file type (PDF, TXT, CSV, DOCX) and size before further processing. | Partly: type and non-empty content are checked; `.json` is recognised but rejected; no size check |
| **FR-3** | **Idempotent processing** | Duplicate uploads are detected with SHA-256 hashing to avoid redundant processing. | Partly: hash of file name + path, not content; check is not atomic |
| **FR-4** | **Async orchestration** | Processing steps are decoupled through a message broker (Service Bus) for independent scaling. | Implemented (topic `idp-documents`, four subscriptions) |
| **FR-5** | **Persistence** | Processing results and document status are stored in Cosmos DB. | Implemented |
| **FR-6** | **External notification** | Stakeholders are notified via Logic Apps on completion or critical failure. | Not implemented |

---

### 3. Non-functional requirements (NFR)
_Operational standards and quality attributes._

#### 3.1 Scalability and performance
* **NFR-1 (Elastic scale):** Handle 0 to 10,000 documents per day without manual intervention (target; not load tested).
* **NFR-2 (Latency):** End-to-end processing time (ingestion to persistence) under 10 seconds for standard documents (target; not measured).

#### 3.2 Security (identity-first)
* **NFR-3 (Identity):** Services communicate using **managed identities**. Blob Storage, Service Bus, Cosmos DB, Key Vault and `AzureWebJobsStorage` use the identity. Exceptions: `APPLICATIONINSIGHTS_CONNECTION_STRING` is an app setting, and role assignments are not yet defined in Bicep.
* **NFR-4 (Encryption):** Data is encrypted at rest (platform default) and in transit; the storage account enforces TLS 1.2 minimum.

#### 3.3 Reliability and resiliency
* **NFR-5 (Fault tolerance):** Retries and **dead-letter queues (DLQ)** for asynchronous steps. Implemented for all Service Bus subscriptions (`maxDeliveryCount: 5`). The Event Grid ingestion step has no dead-letter destination yet.
* **NFR-6 (Observability):** Telemetry goes to **Application Insights** with 5% sampling. End-to-end correlation ID tracking is **not implemented**; see Known limitations in the README.

---

### 4. User persona and use case

> [!IMPORTANT]
> **User story:**
> "As a financial auditor, I want to drop 500 invoices into a folder and see their status updated within seconds, so that I can focus on anomaly detection instead of data entry."

---
