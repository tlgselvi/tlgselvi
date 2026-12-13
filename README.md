<div align="center">

# Tolga Selvi

**Founder & Systems Architect — DESE Ecosystem**  
Building AI-native operations software, multi-tenant Rust backends, and autonomous agent harnesses.

[![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)](https://nextjs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Kotlin](https://img.shields.io/badge/Android%20%2F%20Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![MCP](https://img.shields.io/badge/AI%20Agents%20%26%20MCP-111827?style=flat-square&logo=openai&logoColor=white)](https://modelcontextprotocol.io/)

</div>

---

### What I Build

**DESE OS** is a multi-tenant, AI-native operations and ERP/CRM platform engineered for field-service and engineering companies — unifying customer operations, finance/e-Invoice workflows, stock & RFQ management, real-time voice/messaging, and customer portals under a single high-performance architecture.

```mermaid
flowchart LR
  subgraph Platform["DESE OS Platform"]
    Web["Next.js Web Suite\n(Office · Field · Portal · Admin)"]
    Mobile["Android Field & Voice Client\n(Kotlin)"]
    Rust["Rust Core Workspace\n(API · Worker · AI Gateway)"]
    DB["PostgreSQL 17\n(Strict Multi-Tenant RLS)"]
  end

  subgraph Autonomy["Agentic Engineering Layer"]
    Harness["DESE Harness\n(Policy · Budget Shield · MCP)"]
    Brain["DESE Brain\n(Knowledge · Runbooks · Audits)"]
  end

  Web --> Rust
  Mobile --> Rust
  Rust --> DB
  Harness --> Platform
  Brain --> Harness
```

---

### Core Ecosystem

| System | Scope | Stack |
| --- | --- | --- |
| **DESE OS Platform** | Multi-tenant SaaS core — CRM, field operations, finance, stock/RFQ, customer portal | Rust, SQLx, PostgreSQL 17 (RLS), Next.js, TypeScript |
| **DESE Harness** | Deterministic policy & budget shield, multi-provider AI orchestration, MCP runtime | Rust, TypeScript, MCP |
| **DESE Harness Android** | Mobile companion & real-time voice interface for field teams | Kotlin, Android SDK |
| **DESE Brain** | Institutional memory graph, runbooks, architecture records & audit trails | Local-First Knowledge Engine |

---

### Engineering Principles
- **Multi-tenant by default:** Strict Row-Level Security (RLS) and contract-first OpenAPI schemas.
- **Deterministic safety:** Automated verification gates, reversible migrations, and zero-trust secret hygiene.
- **AI-native workflows:** Specialized agent orchestration with isolated worktrees and cross-verification.
