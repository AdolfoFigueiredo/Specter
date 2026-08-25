# Specter

**Executable contracts. Ghost backends.**

Specter is an open-source platform that lets teams define the behavior of a software system as an **executable contract**.  
From that single definition you can generate a living ghost backend, develop frontend and backend in parallel, produce documentation, and later validate that the real implementation matches what was promised.

---

## The Problem

In most projects the frontend depends on the backend to add content and test flows.  
When the backend is not ready, developers create manual mocks, hardcode data, or invent temporary APIs.  

When the real implementation arrives:
- the frontend has to be rewritten
- data shapes don’t match
- bugs appear
- time is wasted

The root cause is the absence of a **shared, executable source of truth**.

---

## The Solution

Specter turns the definition of the system into a living contract:

```text
Design  →  Contract  →  Ghost Backend  →  Frontend + Backend  →  Validation
```

1. **Design** the system visually or structurally  
   (Entities, Fields, Constraints, Operations, Errors)
2. Obtain an **executable contract**
3. Start a **ghost backend** that already respects the rules
4. Frontend and backend develop **in parallel** against the same contract
5. When the real backend is ready, **validate** it against the original contract

The contract becomes the single source of truth for:
- Mock / Simulation
- Documentation
- Frontend development
- Backend implementation
- Testing & validation

---

## Core Principles

| Principle | Meaning |
|-----------|---------|
| **Contract-first** | Behavior is defined before any implementation |
| **Technology-agnostic** | The contract does not belong to NestJS, Laravel, Spring, etc. |
| **Executable specification** | The contract is not just documentation — it can run |
| **Single source of truth** | Frontend, mock, docs and validation converge to the same definition |
| **Protocol-agnostic core** | REST is the first adapter. GraphQL, gRPC and events come later |

---

## How it works (high level)

```text
                    CONTRACT
                       │
       ┌───────────────┼───────────────┐
       │               │               │
       ▼               ▼               ▼
  Ghost Runtime   Documentation    Testing
       │                               │
       ▼                               ▼
   Frontend                      Real Backend
                                       │
                                       ▼
                               Validation Report
```

---

## Current Status

**Early development — MVP in progress.**

### MVP Scope

- Create Project & Contract
- Define Entities + Fields + basic constraints
- Define Operations (input / output / errors)
- Start Simulation (ghost REST backend)
- Export OpenAPI
- Basic realistic data generation

### Explicitly out of scope for MVP

- Advanced / custom business rules engine
- Validation of real implementations
- Multi-protocol support (GraphQL, gRPC…)
- Sophisticated visual editor
- Contract versioning & breaking-change detection
- Authentication, multi-tenancy, collaboration features

---

## Repository Structure

```text
specter/
├── apps/
│   ├── web/              # Frontend (editor) — planned
│   └── api/              # Platform API — planned
├── packages/
│   ├── core/             # Contract model & types          ✅
│   ├── runtime/          # Simulation engine (OpenAPI…)   ✅ early
│   └── shared/           # Shared utilities
├── examples/
│   └── clinic/           # ClínicaGest example contract   ✅
├── package.json
├── pnpm-workspace.yaml
└── README.md
```

---

## Example (ClínicaGest)

The repository already contains a small example contract under `examples/clinic/`.

It defines:
- Entity `Patient` (id, name, email, birthDate, status)
- Operation `CreatePatient`
- Operation `ListPatients`
- Basic errors (`EMAIL_ALREADY_EXISTS`, `INVALID_BIRTH_DATE`)

This example is used to exercise the core model and the OpenAPI converter.

---

## Getting Started

> The project is still in the foundation phase.  
> Running instructions will appear here as soon as the first Hello World (Contract → OpenAPI → Mock) is working.

```bash
# (coming soon)
pnpm install
pnpm --filter @specter/runtime ...
```

---

## Roadmap (high level)

| Phase | Focus |
|-------|-------|
| **0** | Core model + OpenAPI converter + example |
| **1** | Ghost runtime (mock server from contract) |
| **2** | Minimal platform API |
| **3** | Minimal web editor |
| **4** | Data generation + basic validation |
| **Later** | Real implementation validation, versioning, multi-protocol, richer rules |

---

## Inspiration

Specter draws inspiration from tools such as Apidog, Stoplight, Prism, Mockoon, Specmatic and the broader contract-first / design-first movement — while aiming to be open-source, domain-oriented and focused on executable behavior rather than only HTTP schemas.

---

## License

MIT

---

## Name

**Specter** — the ghost of your future implementation.
