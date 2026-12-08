# Hi, I'm Muhammad "Sal" Salman 👋

**Java Full-Stack Developer — Brooklyn, NY · Open to work**

I build secure backend, full-stack and data software for **fintech and healthcare** — the two fields I know from the inside.

Before software, I spent **10 years running operations in regulated home care**: intake, scheduling, Medicaid and insurance coordination, EVV and authorized-hours rules. Now I turn those same business rules and messy real-world processes into clean, tested, working code.

> **Looking for:** Java / Backend / Full-Stack / Data Engineering roles — especially fintech, payments, and healthcare tech

---

### What I do best

- **Secure REST APIs** — Spring Boot, Spring Security, JWT, role-based access
- **Money movement done right** — double-entry ledgers, idempotency, locking under concurrency, reconciliation
- **High-performance Java** — a stock exchange matching engine that handles ~1.8M orders/second
- **Event-driven systems** — Kafka, sagas with automatic compensation, transactional outbox, idempotent consumers
- **Data pipelines & analytics engineering** — Spark + Apache Iceberg lakehouses (MERGE upserts, partition-scoped refresh, compaction), dbt medallion models, SCD Type 2, Airflow, semantic metrics, data-quality tests
- **AWS data stack** — S3, Glue, Athena (Trino), EMR Serverless, Redshift Serverless, Terraform
- **Healthcare revenue cycle** — X12 835 remittance parsing, CARC denial analysis, A/R aging, authorization and timely-filing controls
- **Healthcare workflows** — scheduling, caregiver matching, GPS EVV clock-in/out, missed-visit alerts
- **Modern frontends** — Angular 18 with signals, standalone components and strict TypeScript
- **Tested, shippable code** — JUnit, MockMvc, embedded Kafka, GitHub Actions CI, Docker, OpenAPI/Swagger

### 🛠 Tech stack

**Backend:** Java · Spring Boot · Spring Security (JWT) · Spring MVC · Spring Data JPA · Hibernate · Spring Kafka · Spring Cloud (Gateway, Eureka) · WebSocket · JDBC · Servlets/JSP  
**Frontend:** Angular 18 (signals) · TypeScript · JavaScript · HTML · CSS · Bootstrap  
**Data & messaging:** Python · SQL · Apache Spark (PySpark) · Apache Iceberg · dbt · Apache Airflow · Trino/Athena · Redshift · DuckDB · PostgreSQL · MySQL · Apache Kafka  
**Cloud:** AWS (S3, Glue, Athena, EMR Serverless, Redshift Serverless, IAM) · Terraform  
**Tools:** Git · GitHub Actions · Docker · Maven · JUnit · MockMvc · Postman · OpenAPI/Swagger

---

### 📌 Featured projects

#### Fintech & payments

| Project | What it is |
|---|---|
| [**stock-exchange-engine**](https://github.com/msalman6040/stock-exchange-engine) | Stock exchange matching engine — price-time priority order book at **~1.8M orders/s**, lock-free single-writer design, crash recovery by journal replay, live WebSocket market data and trading dashboard. *Java, Spring Boot, WebSocket, CI* |
| [**secure-payments-api**](https://github.com/msalman6040/secure-payments-api) | Wallet & payments API — double-entry ledger, idempotency keys, pessimistic locking for concurrent transfers, JWT auth, reconciliation. *Spring Boot, Spring Security, PostgreSQL, Docker, CI* |
| [**secure-payments-web**](https://github.com/msalman6040/secure-payments-web) | Angular front end for the payments API — JWT login, wallet dashboard, retry-safe idempotent payments, balance chart. *Angular 18, TypeScript, RxJS, CI* |
| [**realtime-fraud-monitor**](https://github.com/msalman6040/realtime-fraud-monitor) | Real-time fraud monitoring — explainable rule-based scoring in milliseconds, Kafka streaming, analyst review queue, live WebSocket dashboard. *Spring Boot, Kafka, PostgreSQL, Docker, CI* |
| [**fullstack-banking-app**](https://github.com/msalman6040/fullstack-banking-app) | Full-stack banking app — accounts, deposits, withdrawals and atomic transfers, money never stored as floating point, full transaction ledger. *Spring Boot, JPA, JavaScript* |
| [**smb-funding-marketplace**](https://github.com/msalman6040/smb-funding-marketplace) | Small-business lending marketplace — one application, phone verification, lender-matching engine with estimated amount & APR. *Spring Boot, JPA, JavaScript* |
| [**RPA-fraud-detection-project**](https://github.com/msalman6040/RPA-fraud-detection-project) | SQL analysis flagging fraudulent transactions by zip, IP, email and name patterns. *SQL, data analysis* |

#### Healthcare

| Project | What it is |
|---|---|
| [**medicaid-iceberg-lakehouse**](https://github.com/msalman6040/medicaid-iceberg-lakehouse) | EVV lakehouse on **Spark + Apache Iceberg**, built for AWS — atomic bronze loads, silver `MERGE INTO` that only applies newer versions, gold rewrites only the partitions a batch touched; replay/backfill-safe, compaction and snapshot expiry, time travel, semantic metric layer transpiled to Athena/Trino and Redshift, Terraform (S3, Glue, Athena, EMR Serverless, Redshift Serverless). *PySpark, Iceberg, Airflow, Terraform, CI* |
| [**medicaid-claims-analytics**](https://github.com/msalman6040/medicaid-claims-analytics) | Medicaid claims & billing analytics — parses **X12 835** remittances, matches payments and denials to billed lines, and reports denials by CARC root cause, A/R aging, authorization overruns, timely-filing risk and a ranked billing worklist; 835 balancing checks and dashboard. *Python, SQL, SQLite, pytest, GitHub Actions CI* |
| [**homecare-analytics-lakehouse**](https://github.com/msalman6040/homecare-analytics-lakehouse) | Home care analytics lakehouse — bronze/silver/gold **dbt** models over EVV visit data: SCD Type 2 caregiver pay history, incremental loads, geofence and late-arrival checks, billable minutes, authorized-hours utilization, daily EVV coaching worklist. *Python, SQL, dbt, DuckDB, Airflow, GitHub Actions CI* |
| [**fhir-patient-portal**](https://github.com/msalman6040/fhir-patient-portal) | Patient portal with a real **FHIR R4 API** (HAPI FHIR) — patients, practitioners, appointments and vitals, double-booking prevention, insurance authorized-visit checks. *Spring Boot, Spring Security, PostgreSQL, Docker, CI* |
| [**homecare-scheduler**](https://github.com/msalman6040/homecare-scheduler) | Home care scheduling & EVV — caregiver matching, GPS clock-in/out, missed-visit alerts, authorized-hours tracking. Built from 10 years doing this work by hand. *Spring Boot, JPA, JavaScript* |

#### Distributed systems

| Project | What it is |
|---|---|
| [**order-saga-microservices**](https://github.com/msalman6040/order-saga-microservices) | Order, payment and inventory microservices coordinated by a **Kafka saga** with automatic refunds — transactional outbox, idempotent consumers, dead-letter topics, API gateway. *Spring Boot, Kafka, Spring Cloud Gateway, PostgreSQL, Docker Compose, CI* |
| [**spring-microservices-eureka**](https://github.com/msalman6040/spring-microservices-eureka) | Microservices that discover and call each other by name. *Spring Boot, Spring Cloud Eureka* |

#### Full-stack & foundations

| Project | What it is |
|---|---|
| [**student-management-fullstack**](https://github.com/msalman6040/student-management-fullstack) | Full-stack CRUD app — layered REST API + Angular UI. *Spring Boot, Hibernate, MySQL, Angular* |
| [**AI-Interview-Coach**](https://github.com/msalman6040/AI-Interview-Coach) | GPT-powered app — analyzes a resume and generates tailored interview questions and feedback. *Python, Streamlit, OpenAI API* |

<details>
<summary>More projects</summary>

- [**ticket-booking-rest-api**](https://github.com/msalman6040/ticket-booking-rest-api) — REST API for booking and managing tickets. *Spring Boot, Spring Data JPA, MySQL*
- [**servlet-login-app**](https://github.com/msalman6040/servlet-login-app) — Login/registration with hashed passwords and SQL-injection-safe queries. *Servlets, JSP, JDBC, MySQL*

</details>

---

### 🌎 Languages

English · Spanish · Urdu · Punjabi · Hindi · Arabic — useful for serving diverse patients, clients and teams in NYC healthcare and fintech.

### 📫 Contact

[LinkedIn](https://www.linkedin.com/in/muhammad-sal-salman/) · muhammadsalsalman@gmail.com · Brooklyn, NY
