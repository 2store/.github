# 2store

**A used-goods C2C marketplace** — buyers and sellers trade unique secondhand items with escrow-backed payments, carrier-integrated fulfillment, and trust-and-safety tooling.

## What lives here

This organization hosts the full platform as a spec-first, event-driven microservices workspace:

| Area | Repositories |
|---|---|
| **Workspace** | [`2store`](https://github.com/2store/2store) — repo-of-repos: specifications, business policies, architecture docs, roadmap, overnight automation |
| **Domain services** | `identity-service` · `catalog-service` · `commerce-service` · `payments-service` · `fulfillment-service` · `search-service` · `trust-service` · `notification-service` |
| **Edge** | `api-gateway` — the reactive public edge: JWT/JWKS auth, routing, rate limits |
| **Frontends** | `web-client` (storefront) · `web-admin` (operations console) |

## Engineering principles

- **Spec-first** — every feature starts as a versioned specification; business rules win over implementation convenience
- **Event-driven** — cross-service state travels through the transactional outbox and Kafka, never shared databases
- **Correctness over cleverness** — money and inventory invariants are enforced by database constraints and conditional updates, never check-then-write
- **Hexagonal architecture** — pure domain cores, ports and adapters, enforced by architecture tests
- **Bilingual product, English engineering** — the UI is Vietnamese-default with English fallback; all code and docs are English

## Contributing

Day-to-day work happens on the `develop` branch of each repository. Start at the
[workspace README](https://github.com/2store/2store) — it links the roadmap, the document
authority order, and the agent guides (`AGENTS.md`) that every contributor, human or AI,
is expected to follow.
