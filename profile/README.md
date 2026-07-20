<div align="center">

# Tenoro

**Building the operating system for modern warehouses and retail.**

[![Website](https://img.shields.io/badge/website-tenoro.io-blue)](https://tenoro.io)

</div>

---

## What we do

Tenoro is a warehouse and retail operations platform. We build the software that runs inside real warehouses and real stores: receiving trucks, counting inventory, picking and packing orders, pricing products, and ringing up sales at the register — often on shaky WiFi, with a forklift driving by.

We started because the tools warehouse and retail teams were using were either too rigid (legacy WMS/ERP suites) or too fragile (spreadsheets and one-off scripts). So we're building a platform that is:

- **Modular** — inventory, picking, receiving, cycle counting, slotting, pricing, and order management are independent services, not a monolith you have to take-or-leave.
- **Offline-first at the edge** — our in-store point-of-sale keeps working even when the internet doesn't, and syncs back up transparently once it's online again.
- **Built for scale** — multi-tenant from day one, so the same platform runs one warehouse or hundreds.

## Architecture, briefly

Tenoro is a distributed system of small, focused services rather than one giant application:

- A set of **domain services** (inventory, picking, receipt, orders, pricing, warehouses, cycle counting, quality control, and more) that each own their own data and expose clean APIs.
- A **BPM layer** (built on Camunda 8) to orchestrate multi-step warehouse workflows and decision logic.
- An **edge architecture** for physical retail: an on-premise server runs per store, talks only to a control plane over HTTPS, and keeps a local copy of catalog, pricing, and customer data so the point-of-sale never goes down because the internet did.
- **Observability baked in** — OpenTelemetry across every service, from traces to logs to metrics, because you can't operate a distributed system you can't see into.

On the tech side, that means:

- **Java (Spring Boot)** for domain services, following hexagonal architecture — pure domain logic with zero framework dependencies, adapters for everything else.
- **Node.js (Hono) + TypeScript** for lightweight services and backend-for-frontend layers.
- **React + TypeScript** on the frontend, for both internal operations tooling and customer-facing apps.
- **PostgreSQL** as the backbone datastore, **Kubernetes** for orchestration, and **Keycloak** for auth — including face-based authentication for warehouse floor use cases.
- Property-based testing (jqwik) alongside traditional testing, because inventory math has more edge cases than anyone wants to enumerate by hand.

## Why we think this is interesting

- **Real-world constraints, not toy problems.** Warehouses have latency, connectivity, and hardware constraints that most SaaS never has to think about. Retail stores need to keep selling even when they're cut off from the cloud. Solving that well is a genuinely hard distributed systems problem.
- **Domain-driven, not framework-driven.** We keep business logic free of infrastructure concerns so it can be tested, reasoned about, and evolved independently of whatever framework is trendy this year.
- **We sweat the details that scale badly if ignored** — N+1 queries, multi-tenancy isolation, idempotent workflows, and observability aren't afterthoughts, they're part of how we design services from the start.
- **We build for operators, not for demos.** The people using this software are counting pallets and ringing up customers, not filling out enterprise software surveys. That keeps us honest about what "done" actually means.

## We're hiring

If distributed systems, warehouse logistics, or offline-first architecture sound interesting to you, we're always happy to talk. Check our pinned repositories or reach out through [tenoro.io](https://tenoro.io).
