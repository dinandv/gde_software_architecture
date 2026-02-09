---
name: NeoBank HLD Guide
overview: "Provide a guided structure and artifacts for the NeoBank high-level design assignment: requirements extraction, assumptions/constraints, architecture and data flow diagrams, and a filled document outline aligned to the provided template."
todos:
  - id: extract-reqs
    content: Extract and restate functional/non-functional reqs + constraints
    status: pending
  - id: outline-hld
    content: Draft template-aligned HLD outline with assumptions
    status: pending
    dependencies:
      - extract-reqs
  - id: diagrams
    content: Create Mermaid diagrams for system, flows, deployment
    status: pending
    dependencies:
      - outline-hld
  - id: checklist
    content: Provide section-by-section checklist and guidance
    status: pending
    dependencies:
      - outline-hld
---

# NeoBank HLD Guidance Plan

## Inputs and Scope

- Use requirements and constraints from the assignment slides in `Final Project/assignment` (project description + high-level requirements + non-functional requirements + submission/template guidance).
- Deliver a written HLD outline plus Mermaid diagrams that you can paste into your Word document.

## Deliverables

- A filled HLD document outline aligned to the template sections (General, Requirements, High Level Design, Assumptions, Time Estimation, Limitations, Risks, Open Issues).
- Architecture diagrams (Mermaid) for: high-level system context, core data flows (account info + transfers + fraud checks), and deployment/topology (on-prem + cloud + DR sync).

## Steps

- Extract and restate requirements from the slides (functional + non-functional) and list explicit constraints (CBS on COBOL/zOS, DB2/ADABAS, on-prem + cloud sync, API GW, MVP in 1 year).
- Propose assumptions needed to complete the HLD (e.g., region, cloud provider, identity provider, integration approach to CBS) and mark them clearly.
- Draft the HLD outline mapped to the template sections, including sizing and operational cost assumptions.
- Create Mermaid diagrams for:

    - High-level system diagram with API Gateway, new digital services, integration layer to CBS, on-prem + cloud, and DR replication.
    - Key system flows (account info, transfer with fraud engine modes, open banking API, AI advisor data access).
    - Data stores and data movement (DB2, ADABAS, new data lake/warehouse if needed).

- Provide a concise checklist of what to include in each section and how to tailor it to the course requirements.

## Primary References

- `[D:/Cursor/Courses/Software Architecture/Final Project/assignment/2026-01-27 20 32 34.png]` (Project Description)
- `[D:/Cursor/Courses/Software Architecture/Final Project/assignment/2026-01-27 20 33 46.png]` (Functional Requirements)
- `[D:/Cursor/Courses/Software Architecture/Final Project/assignment/2026-01-27 20 35 06.png]` (Non-Functional Requirements)
- `[D:/Cursor/Courses/Software Architecture/Final Project/assignment/2026-01-27 20 38 52.png]` (Submission Guidelines)
- `[D:/Cursor/Courses/Software Architecture/Final Project/assignment/2026-01-27 20 43 26.png]` (HLD Template Outline)
