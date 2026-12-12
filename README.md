# Architecture-Layer

Central technical hub and canonical reference repository for the **BEAST 3.0** ecosystem, maintained under **New World Order Health and Wellbeing Ministries DAO, LLC**.

`Architecture-Layer` defines the core system doctrine, sovereign layer model, topology schemas, and Phase 1 cryptographic identity and audit primitives shared across downstream BEAST 3.0 services.

---

## Core Capabilities (Phase 1 Baseline)

- **Sign-In With Ethereum (SIWE):** Nonce issuance, cryptographic signature verification, and session lifecycle management (`EIP-4361`).
- **SQLite Persistence:** Lightweight, deterministic local state storage for sessions, nonces, rate-limit windows, and audit records.
- **Rate Limiting:** Request throttling to protect authentication and control-plane endpoints against abuse.
- **Signed Audit Events:** Tamper-evident audit logging for authentication and governance state transitions.
- **Topology & Contract Schemas:** Machine-readable schemas and automated validation tests defining cross-service system topology.

---

## Repository Structure

```text
Architecture-Layer/
├── .github/workflows/                 # Reusable Node.js CI and validation workflows
├── architecture-layer/                # Core module entry points (index.ts)
├── bin/                               # CLI utilities and operational entry scripts
├── docs/                              # BEAST 3.0 documentation baseline
├── schemas/                           # Topology schemas and schema validation tests
├── src/                               # Phase 1 runtime: SIWE auth, SQLite store, rate limiter, signed audit
├── test/                              # Unit and integration test suites
├── architecture-overview.md           # High-level architectural blueprint
├── system-doctrine.md                 # Core engineering, security, and governance principles
├── sovereign-layer-model.md           # Layered sovereignty and trust-boundary specification
├── init-architecture-layer.sh         # Environment and layer initialization script
├── generate-architecture-overview.sh  # Automated architecture overview generator
├── package.json                       # Node/TypeScript dependencies and scripts
└── tsconfig.json                      # TypeScript compiler configuration
