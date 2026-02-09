# High Level Design – NeoBank Digital Leap

**Document version:** 0.1 (draft)  
**Project:** NeoBank Digital Transformation – New Digital Services & Hybrid Cloud

---

## Revision History

| Revision | Date       | Author | Details                    |
|----------|------------|--------|----------------------------|
| 0.1      | YYYY-MM-DD | TODO   | Initial draft from template |

---

## Abstract

NeoBank’s digital transformation introduces a new digital services layer (mobile app, website, Open Banking API, AI financial advisor) while retaining the existing core banking system (CBS) on mainframe (COBOL/z/OS). This HLD describes the high-level architecture: hybrid deployment (on-premises and cloud), integration with legacy DB2 and ADABAS, API Gateway for clients, fraud detection (real-time and offline), and data replication for read scaling and disaster recovery. Target is an MVP within one year supporting 100K digital users, with a path to 1M users in three years.

---

## About this document

The architecture of a system describes its most important components, their relations, and how they interact. This document provides a clear and concise understanding of the system’s design before detailed design and implementation. It describes system architecture and organisation, main components and their relationships, overall data flow and processing, and external systems and dependencies, and is used to communicate the design to stakeholders and the project team.

**Guidance:** Write only relevant information. Short summaries at the start of chapters for product and management; detailed diagrams and flows for developers and system engineers. You can add or remove sections as needed—the template serves your message.

---

## Table of Contents

1. [General](#1-general)
   - 1.1 [Introduction](#11-introduction)
   - 1.2 [Glossary](#12-glossary)
2. [Requirements](#2-requirements)
   - 2.1 [Functional Requirements](#21-functional-requirements)
   - 2.2 [Non-Functional Requirements](#22-non-functional-requirements)
3. [High Level Design](#3-high-level-design)
   - 3.1 [High Level System Diagram](#31-high-level-system-diagram)
   - 3.2 [Design Rules and Principles](#32-design-rules-and-principles)
   - 3.3 [High Level System Flows](#33-high-level-system-flows)
   - 3.4 [Message Schemas](#34-message-schemas)
   - 3.5 [Upgradability](#35-upgradability)
   - 3.6 [Sizing](#36-sizing)
4. [Assumptions](#4-assumptions)
5. [Time Estimation](#5-time-estimation)
6. [Limitations](#6-limitations)
7. [Risks and Mitigations](#7-risks-and-mitigations)
8. [Open Issues](#8-open-issues)

---

## 1. General

### 1.1 Introduction

**Summary (for product/management):** NeoBank is a publicly traded retail bank (1M customers, 10K employees, 200 branches) expanding its e-banking capabilities without replacing the existing core banking platform. This design adds a new digital layer: mobile app, website, Open Banking API, and an AI financial advisor, integrated with the current CBS (COBOL on z/OS, IBM iSeries) and legacy databases (DB2 for transactions, ADABAS for customer information). The system runs in a hybrid model—new on-premises deployment plus cloud—with an API Gateway serving the new channels, fraud detection (real-time and offline), and replication for read scaling and disaster recovery. MVP is targeted at 100K digital users within one year.

**TODO:** Add 2–3 sentences on business drivers (digital experience, time-to-market, regulatory/Open Banking) if desired.

### 1.2 Glossary

| Term / Acronym | Definition |
|----------------|------------|
| **ADABAS** | Legacy database holding customer information; remains on-premises. |
| **CBS** | Core Banking System. NeoBank’s existing COBOL-based system on z/OS (IBM iSeries mainframe). All monetary transactions are executed via CBS. |
| **DB2** | Legacy database for all transactions; remains on-premises. |
| **HLD** | High Level Design. |
| **MVP** | Minimum Viable Product. Here: first production release of new digital services within one year. |
| **Open Banking** | Regulatory framework requiring banks to expose customer data (with consent) to third parties via APIs for competing services. This design exposes an Open Banking–compliant REST API. |
| **z/OS** | IBM mainframe operating system hosting the CBS. |

**TODO:** Add further terms as needed (e.g. API GW, IdP, region, specific cloud provider, DR, RPO/RTO).

---

## 2. Requirements

*Start from this section before the high-level design. Transform product requirements into technical requirements. State any assumptions you make when writing the requirements.*

### 2.1 Functional Requirements

*Each requirement shall be testable and use “shall” for functionality. Use unique tracking IDs (e.g. FN-010, FN-020); after first published revision, do not change IDs (you may add between intervals, e.g. FN-015). You may break down into sub-sections (e.g. Data Flow DF-xxx, User Flow UF-xxx).*

| ID    | Requirement | Notes |
|-------|-------------|--------|
| FN-010 | The system **shall** present account information and balance to the user in the mobile app and website. | Read from CBS/legacy via integration layer; may use replicated read store where allowed by freshness NFR. |
| FN-020 | The system **shall** allow the user to perform a bank transfer to another account in the same bank or to another bank. | Execution of the transfer shall be performed via a CBS transaction. |
| FN-030 | The system **shall** include a fraud detection engine that operates in **real-time** (for immediate transfer path) and in **offline** mode (more data, longer processing). | New component; integration point with transfer flow. |
| FN-040 | When fraud is detected, the system **shall** cancel the transaction and **shall** inform the customer in the application. | User-visible outcome and notification. |
| FN-050 | The system **shall** show a monthly income/expenses report to the user. | Reporting feature; data sourced from transactions/CBS and/or replicated store. |
| FN-060 | The system **shall** expose an Open Banking API over REST, conforming to the applicable Open Banking standard. | External/third-party access to consented data. |
| FN-070 | The system **shall** provide an AI agent that consults the customer financially based on customer data (e.g. cutting expenses, investments). | **Deployment constraint:** this service may run only in the cloud, not on-premises. |

**TODO:** Add any additional functional requirements (e.g. authentication, consent management for Open Banking). Consider sub-sections (User Flow UF-xxx, Data Flow DF-xxx) if the list grows.

### 2.2 Non-Functional Requirements

*Specify how the system performs. Map product NFRs to technical NFRs and assumptions where needed.*

#### 2.2.1 Availability and Recovery

| ID     | Requirement | Notes |
|--------|-------------|--------|
| NF-010 | The system **shall** achieve **99.999%** uptime (five nines). | Drives redundancy, failover, and DR design. |
| NF-020 | The system **shall** ensure **no data loss**. | Affects persistence, replication, and backup strategy. |

**TODO:** Define RPO/RTO targets and how they are met (e.g. replication lag, failover procedure).

#### 2.2.2 Performance and Capacity

| ID     | Requirement | Notes |
|--------|-------------|--------|
| NF-030 | Account information in the app **may** be out of date by up to **24 hours** for incoming transactions from other banks or payments not done through the app. | Allows eventual consistency and read replicas for balance/transaction lists. |
| NF-040 | **All transactions** (e.g. transfers) **shall** be performed using a CBS transaction. | CBS is the single source of truth for monetary transactions. |
| NF-050 | The system **shall** support **100K digital users** within 1 year (MVP). | Informs sizing and scaling strategy. |
| NF-060 | The system **shall** support **1M digital users** within 3 years, all in the same geographic region. | Long-term capacity and scaling. |

**TODO:** Add targets for concurrent users, response time (e.g. ms-level), and throughput if specified.

#### 2.2.3 Security

| ID     | Requirement | Notes |
|--------|-------------|--------|
| NF-070 | The system **shall** provide **secure access** to digital services. | Authentication, authorization, secure channels (TLS). |
| NF-080 | The system **shall** be **GDPR compliant**, including **regional server** (data residency) and the **right to delete all user data**. | Affects deployment region, data location, and deletion procedures. |

**TODO:** Expand with authentication method (e.g. IdP), authorization model, and data deletion flow.

#### 2.2.4 Backward Compatibility

**TODO:** Describe compatibility with existing CBS interfaces, ADABAS/DB2 schemas, and any versioning policy for APIs (e.g. Open Banking API).

#### 2.2.5 Upgradability

**TODO:** Describe how components and services can be upgraded with minimal downtime (e.g. rolling updates, blue-green), and how schema/API changes are managed.

#### 2.2.6 Monitoring and Debugging

| ID     | Requirement | Notes |
|--------|-------------|--------|
| NF-090 | The system **shall** expose **monitoring metrics** for **technical** and **business** insights. | Observability for ops and product. |

**TODO:** List key technical metrics (latency, errors, throughput) and business metrics (e.g. transfers, fraud alerts). Indicate where metrics are collected and how they are consumed.

#### 2.2.7 Deployment

| ID     | Requirement | Notes |
|--------|-------------|--------|
| NF-100 | **MVP** **shall** go live within **1 year**. | Time-to-market constraint. |
| NF-110 | **New digital services** run in both **on-premises** and **cloud** environments; some services **only on-prem**, some **only in cloud** (e.g. AI advisor). | Hybrid deployment and placement rules. |
| NF-120 | The **on-premises** design **shall** sync to a **cloud** environment (e.g. for read scaling, DR, or both). | Replication and/or DR strategy to be detailed in design. |

**TODO:** Summarise deployment topology (which services where), CI/CD expectations if any, and how sync/DR is achieved.

#### 2.2.8 Team and Cost (constraints)

| ID     | Requirement | Notes |
|--------|-------------|--------|
| NF-130 | Team: **60 experienced developers** (mostly **Java** and **AWS**), **5 COBOL** developers. | Technology choices should align with this skillset. |
| NF-140 | **Minimise** storage and processing budget; **present operational cost calculation** (e.g. AWS Calculator, Azure Pricing Calculator). | See section 3.6 Sizing and Assumptions; include cost estimate. |

---

## 3. High Level Design

### 3.1 High Level System Diagram

*Provide a diagram showing the main building blocks: clients (mobile, web, chat), API Gateway, new digital services (on-prem and cloud), integration layer to CBS and legacy DBs, data ingestion/replication, and DR. You can use Draw.io, Excalidraw, Lucidchart, Mermaid, etc., and paste the image or export as PNG/SVG into the final Word document.*

**TODO:** Insert high-level system diagram here (e.g. C4 Level 1 or similar). Suggested elements: Clients (Mobile app, Website, Chat) → API Gateway; Load balancer → New digital services (on-prem + cloud); Integration layer / adapters → CBS (COBOL/z/OS), DB2, ADABAS; Data ingestion / replication (on-prem → cloud, e.g. DB2 → read store); AI service (cloud-only); Production vs Disaster Recovery (optional).

**Placeholder:** *[Diagram to be inserted]*

### 3.2 Design Rules and Principles

**TODO:** List 5–10 design rules or principles (e.g. “All writes to monetary data go through CBS,” “Reads may be served from replicated store when freshness allows,” “AI service runs only in cloud,” “Open Banking API is stateless,” “Use API Gateway as single entry point for clients”).

- **CBS as source of truth:** All transactional writes (e.g. transfers) are executed via the Core Banking System; no bypass.
- **Hybrid placement:** Services are placed on-prem or in cloud according to regulatory and functional constraints (e.g. AI advisor cloud-only).
- **Single entry point:** Client traffic (mobile, web) enters via the API Gateway; no direct access to internal services from the internet.

**TODO:** Add more rules (security, data residency, idempotency, etc.).

### 3.3 High Level System Flows

*Describe the main user and data flows at a high level (no deep dive into every component).*

#### 3.3.1 View account and balance

**TODO:** Describe flow: Client → API GW → [Digital service] → [Read from replicated store or CBS/ADABAS] → response. Mention where 24h staleness applies.

**Summary:** User requests account/balance → API Gateway → digital service → read from replicated read store (or CBS/legacy where required). For data covered by NF-030, reads may be up to 24 hours stale.

#### 3.3.2 Bank transfer with fraud check

**TODO:** Describe flow: Client → API GW → transfer service → fraud engine (real-time) → CBS transaction; on fraud: cancel and notify user. Optionally mention offline fraud analysis.

**Summary:** User initiates transfer → API Gateway → transfer service → real-time fraud check → if OK, execute CBS transaction; if fraud detected, cancel and notify user in app. Offline fraud engine may run with more data and longer processing.

#### 3.3.3 Monthly income/expenses report

**TODO:** Describe flow: Client → API GW → reporting service → data from replicated store or CBS/legacy.

**Summary:** User requests report → API Gateway → reporting service → aggregate data from transactions (replicated store or legacy).

#### 3.3.4 Open Banking API (REST)

**TODO:** Describe flow: Third party (with consent) → API GW (or dedicated OB endpoint) → Open Banking service → access to consented customer data (read-only).

**Summary:** Third-party calls Open Banking REST API with valid consent → gateway → Open Banking service → read consented data (e.g. accounts, transactions).

#### 3.3.5 AI financial advisor

**TODO:** Describe flow: User → API GW → [routing] → AI service (cloud only) → uses customer data (from cloud or synced); response back to user.

**Summary:** User requests advice → API Gateway → AI service (cloud-only) → uses customer data available in cloud → returns recommendation.

**TODO:** Add a diagram for one or two key flows (e.g. transfer + fraud) if required.

### 3.4 Message Schemas

**TODO:** Define high-level message/API contracts for the main flows (e.g. transfer request/response, Open Banking payloads, fraud check request/response). Can be summary table + reference to Open Banking standard where applicable.

| Flow / API | Direction | Summary |
|------------|-----------|--------|
| Transfer   | Client → Server | TODO: Fields (from account, to account, amount, currency, idempotency key?). |
| Transfer   | Server → Client | TODO: Success/failure, transaction id, fraud flag. |
| Open Banking | Third party ↔ Server | Conform to Open Banking standard (REST); TODO: list main resources. |
| Fraud check | Internal | TODO: Input (transaction, user context), output (risk score, decision). |

### 3.5 Upgradability

**TODO:** Describe how services and APIs are upgraded (rolling updates, backward-compatible API versions), and how CBS/legacy interface changes are handled.

- New digital services: deployable independently; API Gateway and versioning allow backward-compatible evolution.
- CBS interface: changes are minimised and coordinated with mainframe team; adapter layer isolates digital services from CBS changes where possible.

### 3.6 Sizing

**TODO:** Provide capacity and cost sizing: e.g. 100K users at MVP, 1M at 3 years; storage and compute assumptions; use AWS Calculator / Azure Calculator and paste or summarise operational cost estimate.

| Dimension | MVP (1 year) | Target (3 years) | Notes |
|-----------|--------------|-------------------|--------|
| Digital users | 100K | 1M | Same region. |
| Concurrent users | TODO | TODO | Derive from peak assumptions. |
| Storage / processing | TODO | TODO | To be estimated with cloud calculator. |
| Operational cost (annual) | TODO | TODO | Present calculation per assignment (NF-140). |

---

## 4. Assumptions

*State assumptions made for this HLD. Challenge ambiguous requirements and document your interpretation (e.g. on-prem vs cloud vs DR).*

- **CBS remains in place:** The existing Core Banking System (COBOL/z/OS) is not replaced; all transactional writes go through it.
- **Hybrid and DR:** On-prem design syncs to cloud; cloud is used for at least one of: read scaling, disaster recovery, or hosting cloud-only services (e.g. AI). Exact DR role (full DR vs minimal on-prem DR) to be confirmed with stakeholders.
- **Region and data residency:** All digital users and relevant data are in a **single geographic region**; GDPR and “regional server” are satisfied by deploying in that region (e.g. EU). *TODO: Specify assumed region and cloud provider.*
- **Identity and access:** *TODO: Assume identity provider (e.g. bank’s IdP, OAuth2/OIDC) and how mobile/web and Open Banking clients authenticate.*
- **AI service:** The AI financial advisor runs **only in the cloud**, not on-premises, as per requirement.
- **24h freshness:** For incoming transactions from other banks and payments not done via the app, account information may be up to 24 hours stale; this allows read replicas and batch sync where appropriate.
- **Team:** 60 Java/AWS-focused developers, 5 COBOL; technology choices favour Java and AWS-compatible stacks for new services.

**TODO:** Add assumptions on integration pattern with CBS (sync vs async, batch vs real-time), choice of read-store technology (e.g. Postgres in cloud), and API Gateway product.

---

## 5. Time Estimation

**TODO:** Provide high-level timeline to MVP (1 year): phases (e.g. foundation, core flows, fraud, Open Banking, AI, hardening), milestones, and dependencies (e.g. CBS interface availability, cloud landing zone).

| Phase | Duration | Main deliverables |
|-------|----------|--------------------|
| TODO  | TODO     | Foundation, API GW, first digital services. |
| TODO  | TODO     | Account/balance, transfer, fraud (real-time). |
| TODO  | TODO     | Reporting, Open Banking API, AI advisor. |
| TODO  | TODO     | DR, monitoring, security, go-live. |

---

## 6. Limitations

**TODO:** List known limitations of this design (e.g. dependency on CBS availability, 24h staleness for some data, single-region, technology constraints, scope exclusions).

- Design is high-level; detailed component design and technology selections are out of scope for this HLD.
- Availability and DR are contingent on CBS and legacy DB availability and replication strategy; exact RPO/RTO depend on final replication and failover design.
- Open Banking scope is limited to what is described in requirements; full compliance checklist and legal review are separate.

---

## 7. Risks and Mitigations

**TODO:** List main risks (e.g. CBS interface volatility, integration complexity, 1-year timeline, skills, cost overrun) and one or two mitigation bullets each.

| Risk | Impact | Mitigation |
|------|--------|------------|
| CBS interface changes or instability | Delays, integration defects | Adapter layer; early agreement on interface contract with mainframe team. |
| 1-year MVP timeline | Scope or quality pressure | Strict MVP scope; prioritise account/balance, transfer, fraud; phase Open Banking and AI. |
| TODO | TODO | TODO |

---

## 8. Open Issues

**TODO:** List open questions for stakeholders (e.g. DR strategy, exact cloud region, IdP choice, Open Banking version, fraud engine vendor).

- Clarify whether cloud is primarily for DR of on-prem, for read scaling, or both.
- Confirm region and cloud provider for cost calculation and data residency.
- Confirm identity provider and authentication flow for mobile, web, and Open Banking.
- Open Banking: which standard version and which endpoints are in MVP scope.

---

*End of HLD document.*
