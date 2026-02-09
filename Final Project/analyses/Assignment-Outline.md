# NeoBank Digital Leap – Assignment Outline & Requirements Summary

## 1. What the assignment expects (outline)

### 1.1 Context (from slides + WhatsApp)

- **Course**: Software Architecture (Global Dev Experts) – Final Project **NeoBank Digital Leap**.
- **Your role**: Architect responsible for designing NeoBank’s **digital transformation** (design only, no implementation).
- **Clarification (Jukka, WhatsApp)**: The organisation wants to **expand e‑banking capabilities while keeping the existing core banking platform** – not replace it. Human resources available reflect that: you’re effectively designing a “wrapper” / new digital layer that works with the old system.
- **Digital transformation (McKinsey)**: Fundamental rewiring to build competitive advantage by continuously deploying tech at scale to improve customer experience and lower costs. Framing: “Not to compete, to survive” – continuously improve and change as technology is integrated and evolving.

### 1.2 Main deliverable

- **One High Level Design (HLD) document** of the system, based on the **provided template**.
- **Single file**: Word document with **all diagrams integrated** (no separate diagram-only submission).
- **No implementation** – only the design. No deep dive into every component; high-level flows are enough.

### 1.3 What you must produce (from submission guidelines)

| Expectation | What it means |
|-------------|----------------|
| **Assumptions & constraints** | State clearly what you assume (e.g. region, cloud provider, identity, integration approach to CBS) and what is fixed (e.g. CBS stays, 1 year MVP). |
| **Requirements** | Document **functional** and **non-functional** requirements (see summaries below). |
| **Design** | **Components**, **flows** (user + data), and **persistency**. Use the template’s HLD section (system diagram, design rules, flows, message schemas, upgradability, sizing). |
| **Diagrams** | Any tool (Draw.io, Excalidraw, Lucidchart, PowerPoint, Visio, Gliffy, StarUML, WebSequenceDiagrams, Eraser.io, Archi, etc.). Paste into the Word file so the final deliverable is one file. |

### 1.4 HLD template structure (from Lesson 1B)

- **1. GENERAL** – Introduction, Glossary  
- **2. REQUIREMENTS** – Functional Requirements; Non-Functional Requirements (Availability/Recovery, Performance/Capacity, Security, Backward Compatibility, Upgradability, Monitoring/Debugging, Deployment)  
- **3. HIGH LEVEL DESIGN** – High-level system diagram, Design rules/principles, High-level system flows, Message schemas, Upgradability, Sizing  
- **4. ASSUMPTIONS**  
- **5. TIME ESTIMATION**  
- **6. LIMITATIONS**  
- **7. RISKS AND MITIGATIONS**  
- **8. OPEN ISSUES**  

Template is a guide: add/remove sections as needed for your message; think about readers (short summaries for product/management, detailed diagrams/flows for developers/engineers).

### 1.5 Important nuance from WhatsApp (Jukka)

- The “Vision” diagram may reflect **oversimplified CTO slides**; in reality there can be **conflicting or unclear requirements**.
- Example: “On-prem design syncs to cloud” and “both on-prem and cloud run new digital services (some only on-prem, some only cloud)” – you may need to **challenge or interpret**: e.g. is cloud mainly for DR of on-prem, or to minimise on-prem DR, or both? Your HLD should state your **assumptions** and **interpretations** where the brief is ambiguous.
- Another clarification: **database replication** (e.g. on-prem DB2 → cloud Postgres) can be for **faster reads** (writes to on-prem DB2, replicate to cloud for read-heavy operations like balance checks; ~2 txns/user/day vs many more reads).

---

## 2. Summary of functional requirements (FRs)

| # | Functional requirement | Notes |
|---|------------------------|--------|
| FR1 | **Show account information and balance** | Users can view their accounts and balances in the new digital channels. |
| FR2 | **Perform bank transfer** (same bank or other bank) | Core transfer capability. |
| FR3 | **Fraud detection** | New fraud detection engine with two modes: **real-time** (immediate transfer path) and **offline** (more data, more processing time). When fraud is detected: **cancel transaction** and **notify customer in the application**. |
| FR4 | **Show monthly income/expenses report** | User-facing reporting in the app. |
| FR5 | **Open Banking API** | Expose an API that conforms to **Open Banking**, over **REST**. |
| FR6 | **AI financial advisor** | An AI agent that gives financial advice based on customer data (e.g. cutting expenses, investments). **Constraint: this service may run only in the cloud, not on-prem.** |

---

## 3. Summary of non-functional requirements (NFRs)

| # | NFR | Detail |
|---|-----|--------|
| NFR1 | **Availability** | **99.999% uptime** (five nines). |
| NFR2 | **Data integrity** | **No data loss.** |
| NFR3 | **Data freshness (relaxed for some data)** | Account information in the app may be **up to 24 hours out of date** for: incoming transactions from other banks, or payments not done through the app. |
| NFR4 | **Transactional authority** | **All transactions must be performed using a CBS transaction** (core banking system remains source of truth for transactions). |
| NFR5 | **Scale (MVP)** | **100K digital users** within 1 year. |
| NFR6 | **Time-to-market** | **1 year for MVP to go live.** |
| NFR7 | **Observability** | **Monitoring metrics** for both **technical** and **business** insights. |
| NFR8 | **Team** | **60 experienced developers** (mostly **Java** and **AWS**). **5 COBOL** developers. (Informs technology and integration choices.) |
| NFR9 | **Cost** | **Minimise storage and processing budget**; **present operational cost calculation** (e.g. AWS Calculator, Azure Pricing Calculator). |
| NFR10 | **Security & compliance** | **Secure access**; **GDPR compliance** – including **regional server** (data residency) and **right to delete all user data**. |
| NFR11 | **Long-term scale** | **1M digital users within 3 years**, all in the **same geographic region**. |

---

## 4. Constraints and givens (from project description)

- **Legacy CBS**: COBOL on **z/OS**, **IBM iSeries Mainframe** – must remain; new design integrates with it.
- **Databases**: **DB2** (all transactions), **ADABAS** (customer information). Optional: **SQL Server** (mentioned in Vision/data ingestion).
- **New on-prem**: You must **define** the new on-prem deployment (hardware + software).
- **Hybrid**: On-prem design **syncs to a cloud environment**; both run **new digital services**; some services **only on-prem**, some **only in cloud** (e.g. AI advisor).
- **Cloud entry**: Cloud has **API Gateway** to serve the **new mobile app and website**.
- **MVP**: **One year** to launch.

---

## 5. Organisation context (for sizing and scope)

- **Publicly traded retail bank**; **1M customers**; **10K employees**; **200 branches**; **founded 1905**.
- **Competitive context**: Traditional landscape challenged by **new regulations** (e.g. divestiture of credit card companies, **Open Banking**) and **technology** (digital payment services offering full financial services).
- **Business objectives**: Remarkable digital experiences; immediate responses for any number of users; low time-to-market for new digital channels and services.
- **Technical objectives**: Support millions of customers; thousands of concurrent users; ms-level response time; 360° unified view of data; fast dev cycle (weeks to launch new application).
- **Technical challenges**: Data in multiple, hard-to-integrate systems; legacy (COBOL, z/OS) not built for required speed/scale/volumes; new system should be **segregated** from apps for **security and cost**.

---

## 6. Next step: how we’re going to attack this

You said you want to **start over** and take a **different approach** from the previous plan (e.g. not the same guided sequence of reqs → outline → Mermaid diagrams → checklist).

Possible directions we can choose from (we can mix or narrow):

1. **Outcome-first** – Define the 3–5 concrete “decisions” or “artifacts” you want to leave the HLD with (e.g. “one system context diagram,” “one cost table,” “one flow for transfers + fraud”), then work backwards.
2. **Risk/ambiguity-first** – List the ambiguous or conflicting points (e.g. on-prem vs cloud vs DR), decide your stance and assumptions, then build the rest of the HLD around those.
3. **Template-first** – Fill the template section by section in order, with a short “what goes here” and a bullet list per section before writing prose.
4. **View-first** – Pick one view (e.g. C4 Level 1, or “user journey: view balance → transfer → fraud”) and get that right, then expand to other sections.
5. **Other** – Your preferred way of working (e.g. diagrams first, or assumptions + constraints first).

Once you pick a direction (or combine a couple), we can break it into concrete steps and start drafting.
