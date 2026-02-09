# NeoBank HLD – TODO Checklist

All open items from `HLD.md`. Check off as you complete them.

---

## Document meta

- [ ] **Revision History** – Fill Date and Author for revision 0.1

---

## 1. General

### 1.1 Introduction
- [ ] Add 2–3 sentences on business drivers (digital experience, time-to-market, regulatory/Open Banking) if desired.

### 1.2 Glossary
- [ ] Add further terms as needed (e.g. API GW, IdP, region, specific cloud provider, DR, RPO/RTO).

---

## 2. Requirements

### 2.1 Functional Requirements
- [ ] Add any additional functional requirements (e.g. authentication, consent management for Open Banking). Consider sub-sections (User Flow UF-xxx, Data Flow DF-xxx) if the list grows.

### 2.2 Non-Functional Requirements

#### 2.2.1 Availability and Recovery
- [ ] Define RPO/RTO targets and how they are met (e.g. replication lag, failover procedure).

#### 2.2.2 Performance and Capacity
- [ ] Add targets for concurrent users, response time (e.g. ms-level), and throughput if specified.

#### 2.2.3 Security
- [ ] Expand with authentication method (e.g. IdP), authorization model, and data deletion flow.

#### 2.2.4 Backward Compatibility
- [ ] Describe compatibility with existing CBS interfaces, ADABAS/DB2 schemas, and any versioning policy for APIs (e.g. Open Banking API).

#### 2.2.5 Upgradability
- [ ] Describe how components and services can be upgraded with minimal downtime (e.g. rolling updates, blue-green), and how schema/API changes are managed.

#### 2.2.6 Monitoring and Debugging
- [ ] List key technical metrics (latency, errors, throughput) and business metrics (e.g. transfers, fraud alerts). Indicate where metrics are collected and how they are consumed.

#### 2.2.7 Deployment
- [ ] Summarise deployment topology (which services where), CI/CD expectations if any, and how sync/DR is achieved.

---

## 3. High Level Design

### 3.1 High Level System Diagram
- [ ] Insert high-level system diagram (e.g. C4 Level 1). Include: Clients → API Gateway; Load balancer → New digital services (on-prem + cloud); Integration layer → CBS, DB2, ADABAS; Data ingestion/replication; AI service (cloud-only); Production vs DR.

### 3.2 Design Rules and Principles
- [ ] List 5–10 design rules or principles (expand beyond the three bullets already there).
- [ ] Add more rules (security, data residency, idempotency, etc.).

### 3.3 High Level System Flows
- [ ] **View account and balance** – Describe full flow: Client → API GW → Digital service → Read from replicated store or CBS/ADABAS; mention where 24h staleness applies.
- [ ] **Bank transfer with fraud check** – Describe full flow including real-time fraud engine and offline analysis; on fraud: cancel and notify user.
- [ ] **Monthly income/expenses report** – Describe flow: Client → API GW → reporting service → data from replicated store or CBS/legacy.
- [ ] **Open Banking API** – Describe flow: Third party (with consent) → API GW → Open Banking service → consented customer data (read-only).
- [ ] **AI financial advisor** – Describe flow: User → API GW → AI service (cloud only) → customer data → response.
- [ ] Add a diagram for one or two key flows (e.g. transfer + fraud) if required.

### 3.4 Message Schemas
- [ ] Define high-level message/API contracts for the main flows (transfer request/response, Open Banking payloads, fraud check request/response). Summary table + reference to Open Banking standard.
- [ ] **Transfer (Client → Server)** – Fields: from account, to account, amount, currency, idempotency key?
- [ ] **Transfer (Server → Client)** – Success/failure, transaction id, fraud flag.
- [ ] **Open Banking** – List main resources (conform to Open Banking REST standard).
- [ ] **Fraud check (internal)** – Input (transaction, user context), output (risk score, decision).

### 3.5 Upgradability
- [ ] Describe how services and APIs are upgraded (rolling updates, backward-compatible API versions), and how CBS/legacy interface changes are handled.

### 3.6 Sizing
- [ ] Provide capacity and cost sizing: 100K users at MVP, 1M at 3 years; storage and compute assumptions; use AWS/Azure calculator and paste or summarise operational cost estimate.
- [ ] **Sizing table** – Fill: Concurrent users (MVP and 3 years).
- [ ] **Sizing table** – Fill: Storage / processing.
- [ ] **Sizing table** – Fill: Operational cost (annual) – present calculation per assignment (NF-140).

---

## 4. Assumptions
- [ ] Specify assumed region and cloud provider (in “Region and data residency” bullet).
- [ ] Assume identity provider (e.g. bank’s IdP, OAuth2/OIDC) and how mobile/web and Open Banking clients authenticate.
- [ ] Add assumptions on integration pattern with CBS (sync vs async, batch vs real-time), choice of read-store technology (e.g. Postgres in cloud), and API Gateway product.

---

## 5. Time Estimation
- [ ] Provide high-level timeline to MVP (1 year): phases, milestones, dependencies (e.g. CBS interface availability, cloud landing zone).
- [ ] **Time table** – Fill Phase 1: duration and main deliverables (foundation, API GW, first digital services).
- [ ] **Time table** – Fill Phase 2: account/balance, transfer, fraud (real-time).
- [ ] **Time table** – Fill Phase 3: reporting, Open Banking API, AI advisor.
- [ ] **Time table** – Fill Phase 4: DR, monitoring, security, go-live.

---

## 6. Limitations
- [ ] List known limitations (e.g. dependency on CBS availability, 24h staleness for some data, single-region, technology constraints, scope exclusions).

---

## 7. Risks and Mitigations
- [ ] List main risks (e.g. CBS interface volatility, integration complexity, 1-year timeline, skills, cost overrun) and one or two mitigation bullets each.
- [ ] **Risks table** – Add more risk rows (replace or expand the TODO row).

---

## 8. Open Issues
- [ ] List open questions for stakeholders (e.g. DR strategy, exact cloud region, IdP choice, Open Banking version, fraud engine vendor).

---

*Source: `HLD.md`. Update this checklist when you add or remove TODOs in the HLD.*
