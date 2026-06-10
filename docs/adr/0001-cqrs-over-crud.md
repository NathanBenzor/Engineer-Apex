# CQRS over standard CRUD architecture

The application separates reads and writes into distinct paths — Queries against a denormalized read model, Commands against normalized write tables — rather than a single CRUD service layer. This was chosen because the two operations have fundamentally different performance and consistency requirements: search needs a fast, filter-optimized view while writes need referential integrity and an auditable PriceHistory. Sharing one model forces compromises on both.

## Considered Options

- **Standard CRUD service layer** — simpler to build, but search queries and write operations would share the same schema, making it harder to optimize either independently and coupling unrelated concerns.
- **CQRS with separate databases** — a stricter form where the read and write models live in different databases, synchronized via events. Rejected as over-engineered for this scale; a Postgres materialized view achieves the read/write separation without the operational overhead of two databases.
