# Software Requirements Specification (SRS)

## Tea Garden ERP System

| Document | Software Requirements Specification |
|----------|-------------------------------------|
| Version | 1.1 |
| Date | April 13, 2026 |
| Status | Draft for review (requirements only) |

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Overall Description](#2-overall-description)
3. [System Architecture and Technology Stack](#3-system-architecture-and-technology-stack)
4. [User Classes and Characteristics](#4-user-classes-and-characteristics)
5. [Operating Environment](#5-operating-environment)
6. [Design and Implementation Constraints](#6-design-and-implementation-constraints)
7. [Assumptions and Dependencies](#7-assumptions-and-dependencies)
8. [External Interface Requirements](#8-external-interface-requirements)
9. [Functional Requirements by Module](#9-functional-requirements-by-module)
10. [API and Security Requirements (JWT)](#10-api-and-security-requirements-jwt)
11. [Non-Functional Requirements](#11-non-functional-requirements)
12. [Cloud Deployment and Compatibility](#12-cloud-deployment-and-compatibility)
13. [Data Model Overview](#13-data-model-overview)
14. [Appendix](#14-appendix)

---

## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification (SRS) defines the functional and non-functional requirements for **Tea Garden ERP**, an integrated system to digitize tea plantation operations including garden management, labour, leaf collection, factory production, inventory, accounts, payroll, sales, and reporting.

This document is intended for stakeholders, product owners, architects, developers (web and Android), QA, and operations teams responsible for delivery and cloud hosting.

### 1.2 Scope

**Tea Garden ERP** shall:

- Provide a **web administration and operations console** built with **React** and **Vite**, usable from head office, garden office, and factory office browsers.
- Expose a **RESTful (and optionally future GraphQL) API** implemented in **PHP Laravel**, serving the web client and **native Android applications**.
- Persist business data in **MySQL** with a schema designed for multi-site tea estates where applicable.
- Authenticate and authorize clients using **JSON Web Tokens (JWT)** with role-based access control (RBAC).
- Be **deployable on standard cloud platforms** (containers or VMs), horizontally scalable at the application tier, with stateless API instances behind a load balancer.

**Out of scope for initial release (may be phased):** iOS native app, drone integration, AI disease detection, GPS mapping beyond basic location capture—unless explicitly added in a later revision.

**Documentation versus implementation (current phase):** This SRS defines *what* the system shall do and *which* technologies and qualities apply. It does **not** constitute delivered software. Application source code, database instances, CI/CD pipelines, and production deployments are **out of scope for this document and for this requirements-only phase**; they begin only when a separate implementation project is authorized. This file is the baseline for future design, estimation, and build work.

### 1.3 Definitions, Acronyms, and Abbreviations

| Term | Definition |
|------|------------|
| ERP | Enterprise Resource Planning |
| JWT | JSON Web Token |
| RBAC | Role-Based Access Control |
| API | Application Programming Interface |
| SRS | Software Requirements Specification |
| P&amp;L | Profit and Loss |
| TLS | Transport Layer Security |
| CORS | Cross-Origin Resource Sharing |
| ORM | Object-Relational Mapping (e.g., Laravel Eloquent) |

### 1.4 References

- Project overview and module list: [`../tea_garden_erp_full_project.md`](../tea_garden_erp_full_project.md)
- JWT: RFC 7519
- OAuth 2.0 (optional future extension for third-party integrations)

### 1.5 Document Overview

Sections 2–7 describe the product context and constraints. Sections 8–10 cover interfaces, APIs, and security. Section 9 details functional requirements by business module. Sections 11–13 cover quality attributes, cloud, and data. Section 14 lists appendices and traceability notes.

---

## 2. Overall Description

### 2.1 Product Perspective

Tea Garden ERP is a **new standalone system** that may integrate with:

- **Digital weighing scales** (serial/USB or vendor SDK) at collection points—integration layer to be abstracted behind a service or gateway where hardware differs.
- **Banking / payment files** (export/import) for payroll in early phases; optional API integrations in later phases.
- **Email/SMS gateways** for notifications (cloud-compatible third-party providers).

The system follows a **client–server model**: React (Vite) SPA and Android native apps are clients; Laravel provides the authoritative business logic and data access layer.

### 2.2 Product Functions (Summary)

The system shall support the eight main modules described in Section 9: Garden Management, Labour Management, Leaf Collection &amp; Weighing, Factory Production, Inventory, Accounts &amp; Payroll, Sales &amp; Auction, and Reporting Dashboard—each backed by Laravel APIs and MySQL persistence.

### 2.3 User Documentation

The delivered product shall include: administrator setup guide (environment, migrations, JWT configuration), API documentation (OpenAPI/Swagger recommended), and end-user help for critical workflows (attendance, leaf entry, production batch).

### 2.4 Apportioning of Requirements

Phasing suggestion:

- **Phase 1:** Auth (JWT), users/roles, master data (gardens, workers, basic inventory), leaf collection, core reports.
- **Phase 2:** Factory production batches, grades, loss tracking, expanded inventory.
- **Phase 3:** Full accounts/payroll, sales/auction, advanced dashboards and exports.

Exact phasing is subject to product owner approval; this SRS states **full** intended capability unless marked as future enhancement inline.

---

## 3. System Architecture and Technology Stack

### 3.1 Prescribed Technology Stack

| Layer | Technology | Responsibility |
|-------|------------|----------------|
| Web frontend | **React 18+** with **Vite** | SPA UI, forms, tables, charts, role-aware navigation |
| Mobile | **Native Android** (Kotlin/Java) | Field attendance, leaf collection, offline-tolerant capture where specified |
| Backend | **PHP Laravel (LTS)** | REST API, validation, business rules, JWT issuance/validation, queues, scheduled jobs |
| Database | **MySQL 8.x** | Relational storage, transactions, reporting queries |
| Authentication | **JWT** (access token; refresh token recommended) | Stateless API authentication between clients and Laravel |
| Real-time (optional) | Laravel Broadcasting + **Pusher-compatible** or **Redis** + WebSockets | Live dashboard updates if required |
| File storage | **S3-compatible** object storage (cloud) | Invoices, exports, attachments |
| HTTP | **HTTPS/TLS 1.2+** everywhere | Encryption in transit |

### 3.2 Logical Architecture

```
[React + Vite SPA] ----HTTPS/JWT----> [Laravel API] ----> [MySQL]
                                              |
[Android Native App] ----HTTPS/JWT---->       +----> [Redis / Queue] (optional)
                                              |
                                              +----> [S3-compatible Storage]
```

- **Stateless API:** JWT carries identity claims; Laravel validates signature and expiry on each request (or uses short-lived access + refresh flow).
- **Cloud compatible:** API and workers run in containers or VMs; MySQL as managed service or self-managed cluster; object storage for blobs; secrets via environment or vault.

### 3.3 Repository and Delivery Structure (Recommended)

- `frontend/` — Vite + React (TypeScript recommended)
- `backend/` or `api/` — Laravel application (API-only mode acceptable)
- `android/` — Native Android project consuming the same API contracts
- CI/CD pipelines build and deploy each artifact independently

---

## 4. User Classes and Characteristics

| User Class | Description | Primary Clients |
|------------|-------------|-----------------|
| System Administrator | Manages tenants (if multi-tenant), sites, users, roles, integrations | Web |
| Estate Manager | Full operational oversight across modules | Web, limited mobile |
| Garden Supervisor | Blocks, workers on site, leaf collection oversight | Web, Android |
| Factory Supervisor | Production batches, grades, output | Web |
| Store Keeper | Inventory movements, stock counts | Web |
| Accountant | Payroll, expenses, P&amp;L views, exports | Web |
| Sales Officer | Buyers, sales, invoices, auction records | Web |
| Field Worker | Self-service limited (e.g., attendance confirm) or none—depending on policy | Android (supervisor-driven entry more common) |

**Note:** Exact role matrix is configurable via RBAC in Laravel; permissions shall be enforceable server-side for every protected endpoint.

---

## 5. Operating Environment

### 5.1 Server

- PHP version aligned with Laravel LTS requirements (e.g., PHP 8.2+).
- MySQL 8.0+ with InnoDB, UTF8MB4 character set.
- Linux-based cloud instances or container orchestration (Kubernetes, ECS, or simpler VM + process manager).

### 5.2 Client

- **Web:** Modern evergreen browsers (Chrome, Edge, Firefox, Safari—last two major versions).
- **Android:** API level per project policy (recommend Android 8.0+ unless constrained by devices in the field).

### 5.3 Network

- Stable HTTPS connectivity for transactional operations; Android app shall handle timeouts and surface retry-safe messaging for supervisors.

---

## 6. Design and Implementation Constraints

- **JWT:** All protected REST routes must validate JWT unless explicitly public (e.g., login, password reset request).
- **CORS:** Vite dev server and production SPA origins must be whitelisted in Laravel CORS configuration.
- **Laravel:** Use API resources for consistent JSON shapes; form requests for validation; policies/gates for authorization.
- **React:** Client-side routing (e.g., React Router); token storage strategy must mitigate XSS (prefer **httpOnly** cookie for refresh token if hybrid cookie approach is adopted; if tokens in memory/localStorage, document risks and mitigate with CSP and strict dependency hygiene).
- **MySQL:** Migrations versioned in Laravel; no ad-hoc schema changes in production without migration files.
- **Cloud:** Configuration via environment variables; no secrets in source control.

---

## 7. Assumptions and Dependencies

- Estates may operate **single-tenant per deployment** initially; multi-tenant (organization_id on rows) may be required—schema shall reserve optional `organization_id` or equivalent if multi-tenant is a goal.
- Weighing scale drivers vary by vendor; **assumption:** first integration is manual weight entry with a pluggable path for device SDK.
- **Dependency:** TLS certificates from cloud provider (e.g., ACM, Let’s Encrypt).
- **Dependency:** NTP-synchronized servers for consistent audit timestamps.

---

## 8. External Interface Requirements

### 8.1 User Interfaces

- **Web (React + Vite):** Responsive layout for desktop-first operations; tablet-friendly screens for warehouse/factory floor where applicable.
- **Android:** Native UI following Material Design guidelines; large touch targets for gloved use where possible; offline queue for defined entities (see NFR).

### 8.2 Hardware Interfaces

- Digital scales: deferred to integration module; system shall accept **manual weight** and **device-provided weight** through a documented internal API or Android bridge.

### 8.3 Software Interfaces

- **Laravel ↔ MySQL:** Eloquent/Query Builder; database transactions for financial and stock movements.
- **React ↔ Laravel:** JSON over HTTPS; standard error envelope (e.g., `message`, `errors` for validation).
- **Android ↔ Laravel:** Same JSON API and JWT flow as web.

### 8.4 Communication Interfaces

- REST JSON, UTF-8, `Content-Type: application/json`.
- Optional: `Accept-Language` for future localization.

---

## 9. Functional Requirements by Module

Requirements are numbered **FR-MODULE-SEQUENCE** for traceability.

### 9.1 Garden Management

| ID | Requirement |
|----|-------------|
| FR-GM-01 | The system shall maintain **estate/garden** master records (name, code, address, area, contact). |
| FR-GM-02 | The system shall manage **blocks/sections** under each garden with identifiers and acreage/hectarage. |
| FR-GM-03 | The system shall track **plant age** and **variety** per block or subsection where applicable. |
| FR-GM-04 | The system shall record **pruning schedules** and actual pruning events with dates and responsible person. |
| FR-GM-05 | The system shall log **fertilizer applications** (product, quantity, date, block, applicator). |
| FR-GM-06 | The system shall support **pest and disease** observation logs with severity, treatment, and follow-up date. |
| FR-GM-07 | The system shall allow **weather** data entry or import (manual daily summary minimum). |
| FR-GM-08 | All garden master changes shall be **auditable** (who/when/what). |

### 9.2 Labour Management

| ID | Requirement |
|----|-------------|
| FR-LM-01 | The system shall register **workers** with personal identifiers, category, employment type, and active status. |
| FR-LM-02 | The system shall maintain **worker categories** (e.g., plucker, factory, staff) and link workers to categories. |
| FR-LM-03 | The system shall record **daily attendance** per worker with date, site, and status (present/absent/leave/half-day as configured). |
| FR-LM-04 | The system shall support **mobile/biometric** attendance capture when Android or integrated hardware posts attendance through the API under authenticated supervisor or device policy. |
| FR-LM-05 | The system shall associate **daily leaf collection totals** with workers where business rules require (see Leaf module). |
| FR-LM-06 | Attendance data shall be **queryable** by date range, garden, and category for payroll preparation. |

### 9.3 Leaf Collection &amp; Weighing

| ID | Requirement |
|----|-------------|
| FR-LC-01 | The system shall record **worker-wise leaf collection** for a given date and collection center. |
| FR-LC-02 | The system shall store **gross weight**, and if applicable **tare** and **net weight** with unit of measure. |
| FR-LC-03 | The system shall support **digital scale** weight submission via API (from Android or middleware) with timestamp and operator. |
| FR-LC-04 | The system shall manage **collection centers** (code, name, garden association). |
| FR-LC-05 | The system shall generate **daily leaf collection reports** filterable by date, center, and worker. |
| FR-LC-06 | The system shall prevent duplicate posting per **defined uniqueness rule** (e.g., one primary line per worker per day per center, configurable). |

### 9.4 Factory Production

| ID | Requirement |
|----|-------------|
| FR-FP-01 | The system shall model production stages: **green leaf → withering → rolling → fermentation → drying → sorting/grading** as configurable workflow or status on a **batch**. |
| FR-FP-02 | The system shall create and track **production batches** with start/end times, input green leaf quantity, and outputs. |
| FR-FP-03 | The system shall maintain **tea grade** master data and assign grades to batch outputs. |
| FR-FP-04 | The system shall calculate **production output** and **factory loss** (input vs output and defined loss buckets). |
| FR-FP-05 | Users with factory roles shall update batch status only according to **role permissions**. |

### 9.5 Inventory / Store

| ID | Requirement |
|----|-------------|
| FR-IV-01 | The system shall track **fertilizer** stock by item, quantity, UOM, and location. |
| FR-IV-02 | The system shall track **machinery parts** and **packaging materials** similarly. |
| FR-IV-03 | The system shall track **finished tea** stock linked to grade and batch where applicable. |
| FR-IV-04 | The system shall support **stock movements** (receipt, issue, transfer, adjustment) with references (PO, work order, sales order as applicable). |
| FR-IV-05 | The system shall support **warehouse/location** master data and stock by location. |
| FR-IV-06 | Stock-on-hand shall be **derivable** from movements (or snapshot with reconciliation rules—implementation choice documented in technical design). |

### 9.6 Accounts &amp; Payroll

| ID | Requirement |
|----|-------------|
| FR-AP-01 | The system shall calculate **worker wages** based on configurable rules (piece rate from leaf, daily wage, hybrid). |
| FR-AP-02 | The system shall generate **salary/payroll runs** per period with approval workflow optional. |
| FR-AP-03 | The system shall record **bank payment** instructions or exported payment files compliant with local banking formats (country-specific detail in implementation phase). |
| FR-AP-04 | The system shall manage **expenses** by category, date, amount, and attachment reference. |
| FR-AP-05 | The system shall provide **P&amp;L summary** inputs from revenue (sales) and expenses with period filters. |
| FR-AP-06 | Financial figures shall respect **RBAC** (sensitive data visible only to finance roles). |

### 9.7 Sales &amp; Auction

| ID | Requirement |
|----|-------------|
| FR-SA-01 | The system shall record **sales by tea grade** with quantity, price, and date. |
| FR-SA-02 | The system shall record **auction sales** with auction reference, lot, and buyer. |
| FR-SA-03 | The system shall maintain **buyer** master data. |
| FR-SA-04 | The system shall generate **invoices** (PDF stored in object storage) with sequential numbering per legal entity rules. |
| FR-SA-05 | Sales shall **reduce finished tea stock** when integrated with inventory rules (configurable timing: on dispatch vs on invoice). |

### 9.8 Reporting Dashboard

| ID | Requirement |
|----|-------------|
| FR-RP-01 | The dashboard shall present KPIs: daily leaf totals, attendance summary, production output, low-stock alerts, sales summary. |
| FR-RP-02 | The system shall provide reports: **Daily Leaf Collection**, **Worker Performance**, **Production Summary**, **Inventory Stock**, **Sales**, **P&amp;L**. |
| FR-RP-03 | Reports shall support **export** (CSV/XLSX/PDF) for authorized users. |
| FR-RP-04 | Report queries shall enforce **garden/site scope** for non-admin users. |

### 9.9 Cross-Cutting Functional Requirements

| ID | Requirement |
|----|-------------|
| FR-XC-01 | The system shall provide **user management** (create, deactivate, reset password flow). |
| FR-XC-02 | The system shall provide **role and permission** management mappable to UI and API. |
| FR-XC-03 | The system shall maintain **audit logs** for security and compliance-critical actions. |
| FR-XC-04 | The system shall support **configurable business parameters** (tax rates, wage rules, document prefixes) stored in DB or config service. |

---

## 10. API and Security Requirements (JWT)

### 10.1 Authentication Flow

| ID | Requirement |
|----|-------------|
| SEC-AUTH-01 | The API shall expose `POST /api/v1/auth/login` (or equivalent) accepting credentials and returning **JWT access token** and optionally **refresh token**. |
| SEC-AUTH-02 | Access tokens shall have **expiry** (recommended ≤ 15–60 minutes); refresh tokens longer-lived with rotation recommended. |
| SEC-AUTH-03 | The API shall expose `POST /api/v1/auth/refresh` when refresh tokens are used. |
| SEC-AUTH-04 | The API shall expose `POST /api/v1/auth/logout` to invalidate refresh tokens server-side when token denylist or session store is used. |
| SEC-AUTH-05 | Passwords shall be stored using **strong one-way hashing** (bcrypt/argon2 via Laravel defaults). |

### 10.2 Authorization

| ID | Requirement |
|----|-------------|
| SEC-AZ-01 | Every protected endpoint shall verify JWT **signature**, **issuer**, **audience** (if used), and **expiration**. |
| SEC-AZ-02 | RBAC shall be enforced in **Laravel middleware/policies**; client UI hiding alone is insufficient. |
| SEC-AZ-03 | **Row-level scope** (e.g., garden_id) shall restrict queries for regional users. |

### 10.3 Transport and Headers

| ID | Requirement |
|----|-------------|
| SEC-TR-01 | All API traffic shall use **HTTPS** in non-development environments. |
| SEC-TR-02 | Clients shall send `Authorization: Bearer <access_token>` for protected routes. |
| SEC-TR-03 | API shall implement **rate limiting** on login and sensitive endpoints. |

### 10.4 React (Vite) Integration

- Store access token in memory where possible; if persisted, document threat model.
- Axios/fetch interceptors attach Bearer token; on `401`, attempt refresh once then redirect to login.
- Environment variables via `import.meta.env` for **API base URL** only (no secrets in frontend bundle).

### 10.5 Android Integration

- Native app obtains JWT from login endpoint; stores refresh token securely (**Android Keystore** / EncryptedSharedPreferences per best practice).
- Certificate pinning optional but recommended for high-threat deployments.

---

## 11. Non-Functional Requirements

### 11.1 Performance

| ID | Requirement |
|----|-------------|
| NFR-PERF-01 | Typical list screens (≤ 5k rows/month estates) shall load primary data within **3 seconds** on a nominal 10 Mbps client under normal server load. |
| NFR-PERF-02 | Critical POST operations (attendance, leaf entry) shall complete within **2 seconds** p95 under nominal load. |
| NFR-PERF-03 | Heavy reports may run **asynchronously** via Laravel queues with user notification when ready. |

### 11.2 Reliability and Availability

| ID | Requirement |
|----|-------------|
| NFR-REL-01 | API shall be deployable as **multiple instances** behind a load balancer with **no in-memory session dependency** for JWT validation (or shared validation key/secret). |
| NFR-REL-02 | Database backups shall be **automated** (cloud provider or cron) with RPO/RTO targets defined at deployment time. |

### 11.3 Security

| ID | Requirement |
|----|-------------|
| NFR-SEC-01 | System shall follow **OWASP ASVS** guidance for API and web clients where applicable. |
| NFR-SEC-02 | **SQL injection** prevented via parameterized queries/ORM. |
| NFR-SEC-03 | **CSRF** mitigated for cookie-based flows; SPA with pure JWT Bearer has reduced CSRF surface—documented. |
| NFR-SEC-04 | **Security headers** on API gateway or Laravel (e.g., HSTS at edge). |

### 11.4 Maintainability

| ID | Requirement |
|----|-------------|
| NFR-MAIN-01 | API versioning prefix (`/api/v1/`) shall allow backward-compatible evolution. |
| NFR-MAIN-02 | OpenAPI 3 specification shall be maintained for public/consumer endpoints. |

### 11.5 Usability and Localization

| ID | Requirement |
|----|-------------|
| NFR-USE-01 | Web UI shall use consistent component library and validation messages. |
| NFR-USE-02 | Date and number formats shall respect user or locale settings (phase 2 if not day one). |

### 11.6 Offline (Android)

| ID | Requirement |
|----|-------------|
| NFR-OFF-01 | Android app shall **queue** defined operations (e.g., attendance, leaf weight) when offline and **sync** when connectivity returns with **idempotency keys** to avoid duplicates. |

---

## 12. Cloud Deployment and Compatibility

### 12.1 Cloud-Native Practices

| ID | Requirement |
|----|-------------|
| CLD-01 | Application configuration shall be **environment-driven** (`APP_KEY`, `DB_*`, `JWT_*`, `FILESYSTEM_DISK=s3`, queue connection). |
| CLD-02 | **Horizontal scaling:** Laravel workers for queues; stateless web/API containers. |
| CLD-03 | **MySQL** may be **managed RDS** (or equivalent) with automated patches enabled per policy. |
| CLD-04 | **Object storage** (S3-compatible) for exports, invoices, and uploads; local disk only for ephemeral processing. |
| CLD-05 | **Secrets** shall be supplied via cloud secret manager or sealed env injection—not baked into images. |
| CLD-06 | **Health checks:** HTTP `/health` or `/up` for load balancer readiness. |
| CLD-07 | **Logging:** structured logs to stdout; aggregation via cloud logging agent. |
| CLD-08 | **CDN** optional for static Vite build assets. |

### 12.2 Deployment Topology (Example)

- **Edge:** TLS termination at load balancer or reverse proxy (nginx, Traefik, ALB).
- **App:** Laravel (Octane optional for performance) + PHP-FPM as appropriate.
- **Data:** MySQL primary; read replica optional for reporting.
- **Cache/Queue:** Redis for cache, sessions (if used), queues, and rate limiting.
- **Frontend:** Static hosting (S3+CloudFront, Netlify, Vercel, or nginx serving `dist/`).

### 12.3 Disaster Recovery

- Documented backup restore drill for MySQL and object storage lifecycle rules (versioning, retention).

---

## 13. Data Model Overview

### 13.1 Core Entities (Indicative)

- `users`, `roles`, `permissions`, `role_user`, `permission_role`
- `gardens`, `blocks`, `plantings`, `pruning_events`, `fertilizer_applications`, `pest_disease_logs`, `weather_records`
- `workers`, `worker_categories`, `attendance_records`
- `collection_centers`, `leaf_collections`
- `production_batches`, `production_stages`, `tea_grades`, `batch_outputs`
- `warehouses`, `inventory_items`, `stock_movements`
- `payroll_runs`, `wage_rules`, `payments`, `expenses`
- `buyers`, `sales`, `auction_sales`, `invoices`
- `audit_logs`, `system_settings`

### 13.2 Integrity

- Foreign keys and indexes on high-cardinality filters (dates, garden_id, worker_id).
- Soft deletes optional for master data; financial records immutable with reversing entries preferred.

---

## 14. Appendix

### 14.1 Traceability

Functional requirements map to modules in [`../tea_garden_erp_full_project.md`](../tea_garden_erp_full_project.md). JWT and cloud sections satisfy stakeholder mandates for **secure, scalable hosting**.

### 14.2 Future Enhancements

- GPS garden mapping, drone monitoring, AI leaf disease detection (as per original project vision).
- OAuth2 / OIDC for enterprise SSO.
- Real-time dashboard via WebSockets.

### 14.3 Glossary (Business)

- **Batch:** A factory run of processing green leaf into made tea stages.
- **Grade:** Classification of made tea for sales and inventory.

---

**End of SRS**
