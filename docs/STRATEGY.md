---

# FinOps & risks

_Cost choices and the main operational risks. Requirements, architecture, infrastructure and CI/CD are covered in their own documents._

## FinOps: cost choices

| Service | SKU / tier (from Bicep) | Cost lever |
| :--- | :--- | :--- |
| **Azure Functions** | Consumption (`Y1` / `Dynamic`) | Pay per execution; scales to zero when idle. |
| **Cosmos DB** | NoSQL API, serverless | No provisioned RU/s; pay per request unit consumed. |
| **Service Bus** | Standard | Fixed base charge plus operations; needed for topics and SQL filters. |
| **Storage** | StorageV2, Standard_LRS, Hot | Pay per GB and transaction. |
| **Event Grid** | System topic | Pay per operation. |
| **Application Insights** | Classic resource (no Log Analytics workspace in Bicep) | 5% sampling (`host.json` and `Program.cs`) to limit ingestion cost. |

Cost target: less than 2 SEK per 1,000 documents (target; not measured).

## Risks and mitigation

* **Load spikes:** Service Bus buffers messages between steps, so a burst of uploads is processed at the rate the functions can handle. Designed for 0–10,000 documents per day (target; not load tested).
* **Failed messages:** After 5 failed deliveries a message is moved to the subscription's dead-letter queue. The DLQ handlers log the reason and save the message to the `deadLetters` Cosmos DB container for manual review.
* **Ingestion failures:** Event Grid retries delivery to `MetadataValidation`, but no dead-letter destination is configured, so documents that keep failing at ingestion are not recorded.
* **Duplicates:** The idempotency check is check-then-write and hashes the file name and path, not the content, so duplicates can slip through under concurrency.
* **Feedback loop:** `PdfGenerator` writes its output to the watched `documents` container, which triggers new executions and adds cost.
* **Access:** Role assignments for the managed identity are not in Bicep, so a fresh deployment does not have the data-plane permissions it needs until they are granted manually.
* **Deploys from pull requests:** `deploy-main.yml` runs on every pull request to `main`, so unreviewed changes can reach Azure.

See "Known limitations & next steps" in the [README](../README.md) for planned fixes.

---
