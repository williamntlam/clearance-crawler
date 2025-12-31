# Technical Specification: Automated Clearance Crawler System

## 1. Project Overview
The **Clearance Crawler** is an automated data pipeline designed to monitor, extract, and aggregate "sale" and "clearance" product information from various clothing retailers. The system architecture is built on a containerized microservices model, utilizing Kubernetes for orchestration to ensure high availability and scheduled execution.



---

## 2. System Architecture

### A. The Scraper (Data Acquisition)
The scraping engine is responsible for the automated retrieval of product data from external websites.
* **Technology:** Node.js with **Puppeteer**.
* **Deployment:** Runs as a **Kubernetes CronJob**. This allows the scraper to spin up, perform its tasks, and spin down, optimizing resource usage.
* **Logic:** Simulates human-level interaction to bypass basic bot detection, navigates dynamic content (SPA), and parses metadata such as original price, clearance price, and size availability.

### B. The Backend (API Layer)
A centralized API serves the collected data to the end-user interface.
* **Technology:** **Express.js** running in Docker containers.
* **Orchestration:** Managed by a Kubernetes Deployment. It is designed to scale horizontally to handle varying traffic loads.
* **Functionality:** Provides RESTful endpoints for filtering by brand, discount percentage, and item category.

### C. The Data Layer (Storage & Connectivity)
The system maintains a persistent record of all scraped items and pricing history.
* **Database:** **MySQL** (Relational Database).
* **The Sidecar Pattern:** To manage secure connections and database tunneling, the application pods utilize a **Sidecar container**. 
    * The sidecar handles the complexity of the database connection (e.g., proxying to a managed database or handling encrypted tunnels).
    * This keeps the application code lightweight and focused solely on business logic.

---

## 3. Infrastructure & Networking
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

## 4. Technical Stack Summary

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

## 5. Security & Best Practices
* **Secret Management:** Sensitive database credentials and API keys are managed via Kubernetes Secrets or an external Secret Manager, injected into the containers at runtime.
* **Resource Limits:** Both the API and the Scraper pods have defined CPU and Memory requests/limits to ensure cluster stability.
* **Stealth Scraping:** Implementation of headers and proxy rotation to ensure reliable data collection without triggering rate-limiting.
