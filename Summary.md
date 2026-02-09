# Software Architecture – Sessions 1 & 2 Summary

## Lesson 1 – Introduction to Software Architecture

### What is architecture?
- The architecture of a system describes its most important **components**, their **relations**, and **how they interact**.
- It is **quality-driven** (not just functionality) and should have **conceptual integrity** (a coherent vision).

### Characteristics of system architecture
- **Multitude of stakeholders** – Many “players” (engineering, IT, business, sales) with different concerns; architecture must balance them.
- **Separation of concerns** – Complexity is reduced by describing the system from different **architectural views** (one per stakeholder concern).
- **Cognitive constraints** – e.g. Conway’s Law: organization structure tends to be reflected in system design.
- **Extra read**: 4+1 view model.

### Role of the architect
- Delivers a solution and high-level design the team can implement.
- Makes and documents decisions about:
  - **Implementation** (folder structure, repo layout)
  - **Design** (server- vs client-side rendering, relational vs non-relational DBs)
  - **Technologies** (REST vs GraphQL, Python/Django vs Node/Express)
  - **System structure** (monolith vs microservices)
  - **Infrastructure** (on-premise vs cloud)

### Breadth vs depth
- For architects, **breadth** (wide understanding of technologies and solutions) is more important than deep expertise in one stack.
- Architects match capabilities to constraints; broad knowledge supports better decisions.

### Design and requirements
- Architecture is a **blueprint**: it surfaces requirements, sets expectations, guides development, and drives implementation.
- **Three forces** that shape design:
  1. **Functional requirements** – What the system does and how components interact.
  2. **Non-functional requirements** – e.g. reliability, availability, maintainability, scalability.
  3. **Restrictions** – Legal, standards, cost, time-to-market, hiring.

### Software quality attributes (examples)
- Conceptual integrity, maintainability, reusability, interoperability, manageability, reliability, scalability, security, performance, availability, supportability, testability, usability, portability, integrality, modifiability, cost and schedule.

---

## Lesson 2 – Architecture Patterns I

### Why patterns?
- Before development, a **suitable architecture** must be chosen to deliver the desired functionality and quality.
- An **architectural pattern** is a general, reusable solution to a commonly occurring problem in a given context (broader than design patterns).

### 1. Layered architecture
- Code is organized in **layers**; data flows from top to bottom (often to a database).
- Typical **four layers**:
  - **Presentation (UI)**
  - **Application (service)**
  - **Business logic (domain)**
  - **Data access (persistence)**
- **Benefits**: separation of concerns, maintainable, testable, clear roles, layers can be updated independently.
- **Challenge**: how to slice responsibilities and define layer boundaries.
- **Tech examples**: React/Vue for UI; API Gateway, Nginx, Django, Spring for routing; SQL/NoSQL (Postgres, MongoDB, Redis, etc.) for data.

### 2. Client–server
- **Client** = requester; **server** = provider; they communicate over a network (often request/reply).
- **3-tier** is a common form: client, server (which can itself be layered), and data.
- Example: browser (client) → server (e.g. layered app) → response back to client.

### 3. Event-driven architecture
- **Event** = significant occurrence or change in state (user action, sensor, system event).
- **Asynchronous**: producer and consumer do not need to wait for each other; systems are not blocked on a single message.
- **Event producers** emit events as messages; **event consumers** receive them via **event channels**; processing is asynchronous.
- Contrast with **synchronous**: strict order, one operation at a time, next step waits for the previous to finish.

### 4. Service-oriented architecture (SOA)
- Business applications built from **services** (software components) that provide business capabilities.
- Services can communicate across platforms and languages; **reuse** (e.g. one auth service for many apps).
- **Enterprise Service Bus (ESB)**: central piece that routes, transforms, and connects services and consumers across technologies.

### 5. Microservices
- Application is a **set of small, independent services**, each implementing a distinct function; together they form the full system.
- Evolved from SOA; well suited to **cloud**.
- Each service has its own **API**; no central ESB – consumers call microservices via their APIs.
- **Benefits**: loosely coupled, easier to change and scale individual services.
- **Communication**: e.g. **events** (publish/subscribe) or **HTTP/REST**.
- **Caveats**: services must be largely independent; not every system fits; network and coordination overhead; many services can make front-end integration and UX (e.g. loading) more complex.

### 6. API gateway / backend-for-frontend
- **Problem**: many microservices make it hard for front-ends to know which service to call.
- **Solution**: an **intermediary layer** (e.g. API gateway) between front-end and microservices: it receives front-end requests, routes to the right service, and returns the response.

### 7. Model–View–Controller (MVC)
- Splits the app into:
  - **Model** – core logic and data (e.g. talks to DB).
  - **View** – UI; presents data to the user.
  - **Controller** – handles user input, talks to Model and View, coordinates flow.
- **Example**: request “list of students” → Controller → Model (DB query) → Controller → View (e.g. HTML) → response to user.

---

**In short**: Lesson 1 covers the **concepts and role** of software architecture (what it is, the architect’s job, quality attributes, requirements). Lesson 2 introduces **reusable architectural patterns** (layered, client–server, event-driven, SOA, microservices, gateway, MVC) you can apply when designing systems.
