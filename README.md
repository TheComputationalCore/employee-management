<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  Employee Management System (Enterprise HRMS) · @TheComputationalCore       -->
<!--  Modular Monolith Workforce Lifecycle, ATS Heuristics & RBAC Platform       -->
<!--  Dual-Theme Vector Architecture (Auto-adapts to Dark & Light Mode)          -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
  <img src="assets/banner-dark.svg" width="100%" alt="Employee Management System — Enterprise HRMS Platform" />
</picture>

<p align="center">
  <a href="https://github.com/TheComputationalCore/employee-management/actions/workflows/ci.yml">
    <img src="https://github.com/TheComputationalCore/employee-management/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI Build Status" />
  </a>
  &nbsp;
  <a href="https://hub.xerj.org/contributors/TheComputationalCore">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/pill-xerj-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="assets/pill-xerj-light.svg" />
      <img src="assets/pill-xerj-dark.svg" alt="XERJ Corpus Hub Contributor — Selected Reference Implementation" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://employee-management-4yjm.onrender.com"><strong>🌐 Live Cloud Deployment</strong></a>
  &nbsp;·&nbsp;
  <a href="api.md"><strong>📘 OpenAPI / REST Docs</strong></a>
  &nbsp;·&nbsp;
  <code>Java 17 / 21</code>
  &nbsp;·&nbsp;
  <code>Spring Boot</code>
  &nbsp;·&nbsp;
  <code>Spring Security</code>
  &nbsp;·&nbsp;
  <code>PostgreSQL (Neon)</code>
  &nbsp;·&nbsp;
  <code>Docker</code>
  &nbsp;·&nbsp;
  <a href="LICENSE"><code>MIT License</code></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ticker-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/ticker-light.svg" />
    <img src="assets/ticker-dark.svg" width="880" alt="Animated Enterprise HRMS Capability Ticker" />
  </picture>
</p>

<p align="center">
  <em>Production-grade modular monolith HRMS orchestrating the complete workforce lifecycle—from <strong>PDF resume parsing, heuristic candidate scoring, and automated offer letter generation</strong> to <strong>onboarding, attendance, leave governance, payroll, and quarterly performance reviews</strong>.</em>
</p>

<p align="center">
  <a href="#-executive-overview">Overview</a>
  &nbsp;·&nbsp;
  <a href="#-role-based-access-control-rbac">RBAC Roles</a>
  &nbsp;·&nbsp;
  <a href="#-platform-capabilities">Capabilities</a>
  &nbsp;·&nbsp;
  <a href="#-application-interface-showcase">Screenshots</a>
  &nbsp;·&nbsp;
  <a href="#-system-architecture--database-schema">Architecture</a>
  &nbsp;·&nbsp;
  <a href="#-docker--cloud-deployment-operations">Deployment</a>
  &nbsp;·&nbsp;
  <a href="#-running-locally">Run Locally</a>
</p>

> [!IMPORTANT]
> **XERJ Corpus Hub Reference Selection:** This implementation (`@TheComputationalCore`, contributor since `2026-10-30`) was selected for the [**XERJ Corpus Hub**](https://hub.xerj.org/contributors/TheComputationalCore)—an open curated reference memory indexed by AI coding agents as a worked architectural example.

> [!NOTE]
> **Live Cloud Demo:** Deployed on Render at [`employee-management-4yjm.onrender.com`](https://employee-management-4yjm.onrender.com). Free-tier web services spin down during inactivity and may take **~30 seconds** to wake on initial visit.

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  EXECUTIVE OVERVIEW & RBAC MATRIX                                           -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🧠 Executive Overview

The **Employee Management System (EMS)** models real-world enterprise HR operations inside a clean, layered **Spring Boot** modular monolith backed by **PostgreSQL (Neon)** and **Spring Security**.

* **End-to-End Lifecycle Automation:** Seamlessly transitions candidates from public job applications and PDF resume screening into onboarded employees with active payroll, attendance, and review cycles.
* **Deterministic Heuristic ATS:** Extracts text from uploaded PDF resumes to compute rule-based skill match scores and highlight missing competencies—transparent and auditable without black-box model drift.
* **Zero-Email Cryptographic Account Activation:** HR issues a single-use onboarding code stored exclusively as a cryptographic hash with a strict **24-hour expiration window**.
* **Full Auditability & Soft-Delete Governance:** Tracks `createdBy` / `updatedBy` metadata across entities and supports non-destructive employee archival and restoration.

## 👥 Role-Based Access Control (RBAC)

| Role | Domain Scope & System Capabilities |
| :--- | :--- |
| **`ROLE_ADMIN`** | Full system governance, user & department administration, payroll execution, and executive analytics dashboards. |
| **`ROLE_HR`** | Job postings, PDF resume screening & shortlisting, interview scheduling, offer letter PDFs, onboarding workflows, attendance, leave approvals, and performance cycles. |
| **`ROLE_EMPLOYEE`** | Self-service portal for daily clock-in/clock-out, leave requests & balance tracking, payslip history, and self-assessment reviews. |

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  PLATFORM CAPABILITIES                                                      -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## ✨ Platform Capabilities

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>🧑‍💼 Core Employee Directory</strong>
      <ul>
        <li>Create, update, soft-delete &amp; restore employee records</li>
        <li>Department hierarchy &amp; organizational role mapping</li>
        <li>Multi-criteria search, filtering &amp; server-side pagination</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <strong>📄 Recruitment &amp; Heuristic ATS</strong>
      <ul>
        <li>Public careers portal &amp; job requisition management</li>
        <li>PDF resume text extraction &amp; rule-based skill-gap scoring</li>
        <li>Interview scheduling, PDF offer letters &amp; 1-click hire conversion</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>🚀 Template-Driven Onboarding</strong>
      <ul>
        <li>Automated onboarding trigger upon candidate conversion</li>
        <li>Role-specific checklist templates &amp; task progress tracking</li>
        <li>Document upload &amp; verification workflows</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <strong>🧾 Attendance &amp; Leave Governance</strong>
      <ul>
        <li>Daily clock-in / clock-out logging &amp; attendance analytics</li>
        <li>Leave application, multi-stage approval &amp; balance ledger</li>
        <li>Exportable attendance &amp; leave reports (PDF / Excel)</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>💰 Payroll &amp; Compensation</strong>
      <ul>
        <li>Automated monthly payroll batch generation</li>
        <li>Itemized earnings/deductions breakdown &amp; payment status tracking</li>
        <li>Dedicated employee self-service payslip archive</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <strong>📊 Performance &amp; Executive Analytics</strong>
      <ul>
        <li>Configurable review cycles (Q1, H1, Annual) with self &amp; manager scoring</li>
        <li>Workforce growth trends &amp; department headcount distribution</li>
        <li>Compensation analytics &amp; recruitment conversion funnel insights</li>
      </ul>
    </td>
  </tr>
</table>

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  APPLICATION INTERFACE SHOWCASE (ALL 6 SCREENSHOTS)                         -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🖥 Application Interface Showcase

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>📈 Executive HRMS Analytics Dashboard</strong><br />
      <sub>Workforce metrics, department trends &amp; operational overview</sub><br /><br />
      <img src="docs/screenshots/dashboard1.png" alt="Executive Dashboard" width="100%" />
    </td>
    <td width="50%" align="center" valign="top">
      <strong>📋 Recruitment &amp; Application Pipeline</strong><br />
      <sub>Candidate shortlisting, status tracking &amp; ATS triage</sub><br /><br />
      <img src="docs/screenshots/applications_1.png" alt="Recruitment Pipeline" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>🔍 Candidate Profile &amp; Resume Heuristic Analysis</strong><br />
      <sub>PDF text extraction, skill-gap detection &amp; interview scheduling</sub><br /><br />
      <img src="docs/screenshots/candidate_1.png" alt="Candidate Profile" width="100%" />
    </td>
    <td width="50%" align="center" valign="top">
      <strong>💰 Monthly Payroll Ledger &amp; Disbursement</strong><br />
      <sub>Salary breakdown, batch processing &amp; payment status</sub><br /><br />
      <img src="docs/screenshots/payroll_records_1.png" alt="Payroll Records" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>⏱ Attendance Tracking &amp; Reporting</strong><br />
      <sub>Clock-in/out logs, leave balances &amp; PDF/Excel exports</sub><br /><br />
      <img src="docs/screenshots/attendance1.png" alt="Attendance Tracking" width="100%" />
    </td>
    <td width="50%" align="center" valign="top">
      <strong>🎯 Performance Review Cycles</strong><br />
      <sub>Self-assessment, manager evaluation &amp; composite scoring</sub><br /><br />
      <img src="docs/screenshots/performance_reviews_1.png" alt="Performance Reviews" width="100%" />
    </td>
  </tr>
</table>

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  SYSTEM ARCHITECTURE & DATABASE SCHEMA                                      -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 📐 System Architecture & Database Schema

### Layered Modular Monolith Architecture

```mermaid
flowchart LR
    Browser[Browser / REST Client] -->|HTTPS + Cookie CSRF| Security[Spring Security Filter Chain<br/>RBAC &amp; BCrypt]
    Security --> Controller[MVC &amp; REST Controllers<br/>OpenAPI 3 / Swagger]
    Controller --> Service[Transactional Service Layer<br/>ATS · Payroll · Onboarding]
    Service --> JPA[Spring Data JPA / Hibernate]
    Service --> FileStorage[Volume / Ephemeral File Storage<br/>Resumes &amp; Offer PDFs]
    JPA --> DB[(PostgreSQL Neon / H2 Dev)]
```

### Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--|| EMPLOYEE : maps
    EMPLOYEE ||--o{ ATTENDANCE : has
    EMPLOYEE ||--o{ PAYROLL : receives
    EMPLOYEE ||--o{ PERFORMANCE_REVIEW : evaluated
    EMPLOYEE ||--o{ LEAVE_REQUEST : requests
    JOB ||--o{ APPLICATION : receives
    APPLICATION ||--o{ INTERVIEW : schedules
    APPLICATION ||--|| OFFER_LETTER : generates
```

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  TECHNOLOGY STACK & PROJECT STRUCTURE                                       -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🛠 Technology Stack

| Layer / Domain | Technology & Tooling |
| :--- | :--- |
| **Language & Framework** | Java 17 / 21 · Spring Boot · Spring MVC · Spring Data JPA (Hibernate) |
| **Security & Auditing** | Spring Security (RBAC) · BCrypt · Cookie-Based CSRF · JPA Auditing (`createdBy` / `updatedBy`) |
| **Frontend & Reporting** | Thymeleaf · HTML5 / CSS3 · PDF & Excel Report Generation |
| **Document Parsing** | PDF Text Extraction & Rule-Based Heuristic Resume Scoring |
| **Database & Migrations** | PostgreSQL (Neon Serverless) · H2 (In-Memory Dev) · Flyway (Dev) |
| **API Documentation** | Swagger UI (`/swagger-ui.html`) · OpenAPI 3 JSON (`/v3/api-docs`) |
| **DevOps & Hosting** | Multi-Stage Docker · Docker Compose · GitHub Actions (`ci.yml`) · Render Cloud |

## 🗂 Project Structure

```text
employee-management/
├── .github/workflows/
│   └── ci.yml                      # Java 17 & 21 matrix Maven build & artifact pipeline
├── assets/
│   ├── banner-dark.svg             # Animated dark-mode HRMS lifecycle & RBAC banner
│   ├── banner-light.svg            # Animated light-mode HRMS lifecycle & RBAC banner
│   ├── pill-xerj-dark.svg          # XERJ Corpus Hub dark-mode badge
│   ├── pill-xerj-light.svg         # XERJ Corpus Hub light-mode badge
│   ├── ticker-dark.svg             # Animated dark-mode feature ticker
│   └── ticker-light.svg            # Animated light-mode feature ticker
├── docs/
│   └── screenshots/                # 6 module walkthrough captures
├── src/
│   └── main/
│       ├── java/com/empmgmt/
│       │   ├── config/             # Security, OpenAPI & web configuration
│       │   ├── controller/         # Thymeleaf MVC & REST API controllers
│       │   ├── model/              # JPA entities, enums & audit fields
│       │   ├── repository/         # Spring Data JPA repositories
│       │   ├── security/           # RBAC policies & OTP onboarding verification
│       │   ├── service/            # Service interfaces
│       │   │   └── impl/           # Business logic implementations
│       │   └── util/               # PDF parsing, heuristic scoring & export helpers
│       └── resources/
│           ├── static/css/         # Application stylesheets
│           ├── templates/          # Server-rendered Thymeleaf views
│           ├── application.properties
│           ├── application-dev.properties
│           └── application-prod.properties
├── api.md                          # Detailed REST API contract
├── architecture.md                 # System architecture specification
├── database.md                     # Relational schema documentation
├── Dockerfile                      # Multi-stage Maven build + lightweight JRE runtime
├── docker-compose.yml              # Local containerized stack
├── docker-compose.prod.yml         # Production container configuration
└── docker-compose.test.yml         # CI / testing container configuration
```

### Monorepo Documentation & OpenAPI Endpoints

* **Swagger UI:** `/swagger-ui.html`
* **OpenAPI 3 JSON Spec:** `/v3/api-docs`
* **Technical Docs:** [`api.md`](api.md) · [`architecture.md`](architecture.md) · [`database.md`](database.md)

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  SECURITY, DOCKER & CLOUD DEPLOYMENT OPERATIONS                             -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🔐 Security & Operational Architecture

* **Authentication & CSRF:** Form-based authentication with Spring Security, BCrypt password hashing, and cookie-based CSRF tokens.
* **No-Email Employee Password Setup:** HR generates a single-use onboarding code directly in the employee directory. The code expires after **24 hours**, is persisted strictly as a cryptographic hash, and must be shared privately with the employee.

> [!WARNING]
> **Production Database & Storage Guardrails:**
> * **Schema Migrations:** Automatic DDL changes remain disabled in `prod` for both Hibernate and Flyway. The live Neon PostgreSQL instance differs from `V1__initial_schema.sql` (two nullable account-setup columns from V2 were applied manually on `2026-10-28`). Do not enable Flyway in production without a reviewed baseline plan.
> * **File Persistence:** Docker Compose mounts a named volume for uploaded resumes and onboarding documents. Render's free tier uses an ephemeral filesystem, so uploaded files reset upon container restart or redeployment.

### 🐳 Docker Compose Topologies

| Compose File | Environment | Purpose |
| :--- | :--- | :--- |
| `docker-compose.yml` | Local Development | Runs application container with persistent named upload volume |
| `docker-compose.prod.yml` | Production | Production runtime configuration |
| `docker-compose.test.yml` | CI / Testing | Isolated container verification environment |

### 🔁 CI/CD Pipeline

GitHub Actions (`.github/workflows/ci.yml`) executes a **Java 17 & Java 21 matrix build** running the Maven verification lifecycle and uploading build artifacts on push/PR to `main`. *(Note: Automated behavioral test suites are planned for the next milestone.)*

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  ENVIRONMENT CONFIGURATION & LOCAL EXECUTION                                -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## ⚙️ Environment Profiles & Configuration

| Profile | Database Engine | Schema Strategy | Intended Usage |
| :--- | :--- | :--- | :--- |
| `dev` | In-Memory H2 | Hibernate auto-creates local demo schema | Local development & evaluation |
| `prod` | PostgreSQL (Neon) | DDL auto-generation disabled | Render cloud deployment |

### `.env.example`

```env
SPRING_DATASOURCE_URL=jdbc:postgresql://...
SPRING_DATASOURCE_USERNAME=postgres
SPRING_DATASOURCE_PASSWORD=secret
SPRING_PROFILES_ACTIVE=prod
```

## ▶️ Running Locally

### Option 1: Maven (`dev` Profile with H2)

```bash
git clone [https://github.com/TheComputationalCore/employee-management.git](https://github.com/TheComputationalCore/employee-management.git)
cd employee-management

SPRING_PROFILES_ACTIVE=dev mvn clean package
SPRING_PROFILES_ACTIVE=dev java -jar target/employee-management-2.0.0.jar
```

### Option 2: Docker Compose

```bash
docker compose up --build
```

Once running, open **`http://localhost:8080`** in your browser.

---

<p align="center">
  <strong>MIT License</strong> © 2025–2026 <a href="https://github.com/TheComputationalCore"><strong>Dinesh Chandra (@TheComputationalCore)</strong></a> · <a href="https://hub.xerj.org/contributors/TheComputationalCore">XERJ Corpus Hub</a><br />
  <sub>Engineered with clean modular architecture, deterministic ATS heuristics, and role-based enterprise governance.</sub>
</p>
