# Technical Specification: Automated Clearance Crawler System

## 1. Project Overview
The **Clearance Crawler** is an automated data pipeline designed to monitor, extract, and aggregate "sale" and "clearance" product information from various clothing retailers. The system architecture is built on a containerized microservices model, utilizing Kubernetes for orchestration to ensure high availability and scheduled execution.



---

## 2. Core Architecture Components

### 2.1. Ingestion & Discovery (Producer)
* **Hourly Cron Trigger:** A scheduled job kicks off the "Discovery" phase.
* **Go Discovery Workers:** These instances navigate to the main clearance landing pages (e.g., Abercrombie Men’s Sale) and extract all individual product links.
* **Message Queue (NATS / RabbitMQ):** * Acts as a buffer to handle **Backpressure**.
    * Supports **Parallelism** by allowing multiple consumer workers to pull jobs.
    * Ensures **Retries** if a specific product page fails to load.

### 2.2. Processing & Storage (Consumer)
* **Go Processing Workers:** Pull URL jobs from the queue to perform deep scraping.
* **URL Normalization:** Strips tracking parameters (UTM, nav-grid, etc.) to ensure a single "Source of Truth" link.
* **Hashing for Uniqueness:** * The **Primary Key (ID)** is a hash of the normalized URL (e.g., `58724332-seq58`).
    * This enables $O(1)$ lookups and prevents duplicate entries for the same color/style.
* **NoSQL Database:** * Optimized for **Fast Writes** and horizontal sharding.
    * **Read Replicas:** Dedicated nodes serve frontend traffic so that heavy write operations during a scrape do not slow down the user experience.



---

## 3. Storage Strategy

| Component | Logic | Purpose |
| :--- | :--- | :--- |
| **Primary DB** | NoSQL (e.g., MongoDB/DynamoDB) | High-velocity "Bulk Upserts" of product metadata. |
| **Primary Key** | Hashed URL String | Ensures uniqueness across shards and speeds up reads. |
| **Metadata** | Immutable | Product names/materials are saved once; subsequent scrapes only update timestamps. |
| **Cache** | Redis | Caches the most frequently viewed items/categories to minimize DB load. |

---

## 4. Availability & Removal (Lazy Deletion)

To keep the frontend fast, the system utilizes a **two-phase cleanup strategy** instead of immediate deletions.

### 4.1. Phase 1: The Freshness Window (Frontend-Facing)
The frontend does not rely on a "deleted" flag. Instead, it filters items based on how recently they were seen by the scraper.
* **Frontend Query:** `WHERE last_seen_at > (CurrentTime - 2 Hours)`
* **Effect:** If an item is not found in the most recent hourly scrape, its timestamp becomes "stale," and it naturally disappears from the UI without any heavy database operations.

### 4.2. Phase 2: Deferred Cleanup (Background)
A "housekeeping" job runs during low-traffic periods (e.g., daily at 4:00 AM) to manage the long-term lifecycle of data:
* **Soft Deletes:** Marks items as `inactive` if they haven't been seen in > 24 hours.
* **Archiving:** Moves expired items to a `historical_prices` collection for trend analysis.
* **Maintenance:** Performs database compaction and index optimization.



---

## 5. Summary of System Trade-offs
* **Consistency:** Eventual consistency is accepted. Stale reads (up to 1 hour) are fine for clearance clothing.
* **Performance:** Prioritizes write speed and horizontal scalability.
* **Efficiency:** Bulk writes and "Mark and Sweep" logic reduce the total number of I/O operations.

---

## 6. Future Enhancements
* **Price Tracking:** Leveraging the `historical_prices` archive to show users price-drop graphs.
* **CDN Integration:** Using a CDN to cache the API responses for "Active" items, refreshing only after the hourly "Sweep" is complete.

---

## 7. Infrastructure & Networking
The architecture is designed to be **provider-agnostic**, allowing for deployment on various Kubernetes environments.

### Orchestration Suggestions
* **Managed Services:** High-scale environments where the control plane is managed by the provider.
* **Lightweight K8s (K3s/MicroK8s):** Cost-effective options for hosting on independent VPS providers.
* **Self-Managed Nodes:** Direct installation on bare metal or ARM-based cloud instances.

### Networking Flow
1.  **Ingress:** A Kubernetes Ingress Controller (e.g., NGINX) receives external traffic.
2.  **Load Balancing:** A Global Load Balancer provides a static IP and handles SSL termination (HTTPS).
3.  **Service Routing:** Internal Kubernetes Services route traffic to the active Express.js pods using selectors.

---

## 8. Technical Stack Summary

| Component | Technology |
| :--- | :--- |
| **Orchestration** | Kubernetes (K8s) |
| **API Framework** | Express.js |
| **Scraping Engine** | Puppeteer |
| **Scheduling** | K8s CronJobs |
| **Database** | MySQL |
| **Connectivity** | Sidecar Proxy Pattern |
| **Containerization** | Docker |

---

## 9. Security & Best Practices
* **Secret Management:** Sensitive database credentials and API keys are managed via Kubernetes Secrets or an external Secret Manager, injected into the containers at runtime.
* **Resource Limits:** Both the API and the Scraper pods have defined CPU and Memory requests/limits to ensure cluster stability.
* **Stealth Scraping:** Implementation of headers and proxy rotation to ensure reliable data collection without triggering rate-limiting.
