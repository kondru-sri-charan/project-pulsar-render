# 🚀 Project Pulsar: A Real-Time Trending Products Engine

<p align="center">
  <img src="https://img.shields.io/badge/Java-17-blue?logo=java&logoColor=white" alt="Java 17"/>
  <img src="https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen?logo=spring&logoColor=white" alt="Spring Boot 3.x"/>
  <img src="https://img.shields.io/badge/Docker-Enabled-blue?logo=docker&logoColor=white" alt="Docker Enabled"/>
  <img src="https://img.shields.io/badge/License-MIT-yellow" alt="License: MIT"/>
</p>

<p align="center">
  <i>A fully containerized, event-driven data pipeline to ingest, process, and serve real-time trending data.</i>
</p>

<!--
INSTRUCTION:
1. Create a folder named `.github/images/` in your project's root directory.
2. Upload your main "System Architecture Diagram" image to this folder (e.g., `architecture-flow.png`).
3. Replace this entire comment block with the following Markdown tag, which will center the main diagram.

-->
<p align="center">
  <img src="/architectureflow.png" alt="Project Pulsar System Architecture"/>
</p>
## 📋 Table of Contents

- [What is Project Pulsar?](#-what-is-project-pulsar)
  - [Key Features](#-key-features)
- [🏛️ Architectural Deep Dive](#️-architectural-deep-dive)
  - [Architectural Reasoning](#-architectural-reasoning)
  - [The Write Path: Data Ingestion](#-the-write-path-data-ingestion)
  - [The Read Path: Data Retrieval](#-the-read-path-data-retrieval)
- [🛠️ Technology Stack](#️-technology-stack)
- [🚀 Getting Started](#-getting-started)
  - [Prerequisites](#-prerequisites)
  - [Installation & Execution](#-installation--execution)
  - [Verification](#-verification)
- [⚠️ Important Security Note](#️-important-security-note)
- [📚 In-Depth Diagrams (Expandable)](#-in-depth-diagrams-expandable)
- [Future Work & Improvements](#-future-work--improvements)
- [License](#-license)

---

## 💡 What is Project Pulsar?

Project Pulsar is a robust, back-end system that simulates the core of a modern trending-engine. It's designed to handle a high-throughput stream of events (e.g., "a user viewed a product"), process them in a fault-tolerant way, and provide a simple API to query the aggregated results in real-time.

This project serves as a blueprint for building scalable, event-driven microservices using best-in-class, cloud-native principles, fully containerized for development and deployment.

### ✨ Key Features

*   **⚡ Real-Time Processing:** Events are ingested and processed with minimal latency.
*   **🔗 Decoupled Architecture:** A Pub/Sub message broker ensures the event producer and consumer are completely independent, enhancing resilience and scalability.
*   **🛡️ Fault-Tolerant & Durable:** Messages are persisted in the queue until successfully processed. No data is lost, even if consumer services fail.
*   **🗄️ Atomic & Consistent Writes:** Leverages Firestore's atomic increment operations to prevent race conditions and ensure data integrity under concurrent processing.
*   **🐳 Fully Containerized:** The entire stack (application, emulators, networking) is defined in Docker Compose for a one-command setup on any machine.
*   **☁️ Cloud-Native Design:** Built with Google Cloud services (Pub/Sub, Firestore) but runs locally using official emulators, making the transition to a real cloud environment seamless.

---

## 🏛️ Architectural Deep Dive

The architecture is designed for scalability and resilience. At its heart, it's a classic Producer-Consumer pattern, decoupled by a message queue.

### 🤔 Architectural Reasoning

The technology choices were deliberate to achieve specific architectural goals:

*   **Why a Message Queue (Pub/Sub)?**
    *   **Decoupling:** The producer's only job is to fire events. It doesn't need to know who is listening, how many listeners there are, or if they are even online. This is the cornerstone of a scalable microservice architecture.
    *   **Durability & Resilience:** If the consumer application crashes, messages are safely held by Pub/Sub. When the app restarts, it can pick up right where it left off, ensuring no data loss.
    *   **Scalability:** To handle more events, we can simply add more consumer instances (`pulsar-app` containers). Pub/Sub will automatically distribute the messages among them without any code changes.

*   **Why a NoSQL Database (Firestore)?**
    *   **Performance for Use Case:** Our primary operations are simple key-value writes and increments (`product-id` -> `view-count`). A relational database would be overkill and potentially slower for this specific, high-volume task.
    *   **Schema Flexibility:** Firestore doesn't require a predefined schema. We can add new fields to our documents without migrations, which is ideal for rapid development and evolving requirements.
    *   **Atomic Operations:** Firestore's native `FieldValue.increment()` operation is the secret sauce. It's an atomic, server-side transaction that guarantees data consistency, which is notoriously difficult to manage manually when multiple consumers are writing to the same record simultaneously.

### ➡️ The Write Path: Data Ingestion

This is the primary pipeline for an event, from its birth to its persistence in the database.

<!--
INSTRUCTION:
1. Upload your "Write Path Sequence Diagram" to `.github/images/` (e.g., `sequence-write-path.png`).
2. Replace this comment with the Markdown tag:

-->
![Write Path Sequence Diagram](/sequence-write-path.png)
### ⬅️ The Read Path: Data Retrieval

This flow is how a client queries the system to get the final, aggregated results.

<!--
INSTRUCTION:
1. Upload your "Read Path Sequence Diagram" to `.github/images/` (e.g., `sequence-read-path.png`).
2. Replace this comment with the Markdown tag:
![Read Path Sequence Diagram](.github/images/sequence-read-path.png)
-->
![Read Path Sequence Diagram](/sequence-read-path.png)
---

## 🛠️ Technology Stack

| Category                   | Technology                                    | Purpose                                                       |
| -------------------------- | --------------------------------------------- | ------------------------------------------------------------- |
| ⚙️ **Backend & Framework**  | Java 17 / Spring Boot 3 / Spring Cloud GCP    | Core application logic, REST API, scheduling, cloud integration |
| 📦 **Containerization**    | Docker / Docker Compose                       | Building images and orchestrating the multi-container environment |
| ☁️ **Infrastructure**        | Google Cloud Pub/Sub & Firestore (emulated)   | Message broker for decoupling; NoSQL database for persistence |
| 📋 **Build & Dependencies** | Apache Maven                                  | Project building and dependency management                    |

---

## 🚀 Getting Started

Follow these steps to get a fully-functional instance of Project Pulsar running on your local machine.

### ✅ Prerequisites

*   [**Git**](https://git-scm.com/) - For cloning the repository.
*   [**JDK 17 or later**](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html) - For the Java runtime.
*   [**Apache Maven**](https://maven.apache.org/download.cgi) - For building the project.
*   [**Docker & Docker Compose**](https://www.docker.com/products/docker-desktop/) - The core of the execution environment.

### ⚙️ Installation & Execution

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/YOUR_USERNAME/project-pulsar.git
    cd project-pulsar
    ```

2.  **Build and Run with Docker Compose:**
    This single command will build the Java application, create the Docker image, and start both the `pulsar-app` and `gcp-emulators` containers in a networked environment.
    ```bash
    docker-compose up --build
    ```
    The `--build` flag is important as it tells Docker to re-compile your Java code. Omit it for faster startups if you haven't changed the code.

### 🔍 Verification

Once the containers are up and running, you can verify that the system is working as expected.

1.  **Check the Logs:**
    You'll see the producer logging messages about publishing events and the consumer logging messages about receiving and processing them.
    ```bash
    docker-compose logs -f pulsar-app
    ```

2.  **Call the API Endpoint:**
    After a minute or two (to allow some data to be generated), use cURL or a browser to hit the trending endpoint.
    ```bash
    curl -s http://localhost:8080/api/trending | json_pp
    ```
    *(`json_pp` or a similar tool like `jq` will pretty-print the JSON output.)*

    **You should see a response like this:**
    ```json
    [
      {
        "productId": "product-42",
        "viewCount": 210
      },
      {
        "productId": "product-15",
        "viewCount": 205
      }
    ]
    ```

---

## ⚠️ Important Security Note

This repository contains credentials files (`*.json`, `*.xlsx`) for demonstration purposes. **Storing secrets in a Git repository is a critical security vulnerability.**

**In a real-world scenario, you must:**
1.  **Remove** these files from the repository.
2.  Add their patterns (`*.json`, `*.xlsx`) to the `.gitignore` file.
3.  Load credentials securely at runtime using **environment variables** passed through Docker Compose or a dedicated secrets management tool (e.g., HashiCorp Vault, GCP Secret Manager).

---

## 📚 In-Depth Diagrams (Expandable)

<details>
<summary><strong>Application Class Diagram</strong></summary>

<!--
INSTRUCTION:
1. Upload your "Class Diagram" to `.github/images/` (e.g., `class-diagram.png`).
2. Replace this comment with the Markdown tag:
![Application Class Diagram](.github/images/class-diagram.png)
-->
</details>

<details>
<summary><strong>Database (Firestore) Schema</strong></summary>

<!--
INSTRUCTION:
1. Upload your "Data Model / ER Diagram" to `.github/images/` (e.g., `er-diagram.png`).
2. Replace this comment with the Markdown tag:
![Data Model Diagram](.github/images/er-diagram.png)
-->
</details>

<details>
<summary><strong>Production Deployment Architecture</strong></summary>

<!--
INSTRUCTION:
1. Upload your "Production Deployment Diagram" to `.github/images/` (e.g., `deployment-diagram.png`).
2. Replace this comment with the Markdown tag:
![Production Deployment Diagram](.github/images/deployment-diagram.png)
-->
</details>

---

## 🔮 Future Work & Improvements

This project provides a solid foundation. Future enhancements could include:
*   **Kubernetes Deployment:** Creating Helm charts to deploy the application on a Kubernetes cluster for auto-scaling.
*   **Authentication & Authorization:** Securing the API endpoint with Spring Security (e.g., JWT).
*   **Frontend Application:** Building a simple React or Vue.js frontend to visualize the trending products in real-time.
*   **Enhanced Metrics & Monitoring:** Integrating Prometheus and Grafana to monitor event throughput, processing latency, and system health.

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
