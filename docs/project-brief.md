# P1 — Project Brief

## Objective

Convert product signup and usage events into explainable, auditable sales handoffs in HubSpot without creating unnecessary sales activity.

## System boundary

- Product event producer: synthetic B2B SaaS signup and usage events.
- n8n: event validation, identity resolution, deterministic qualification, routing, and CRM orchestration.
- PostgreSQL / Supabase: event ledger, identity mappings, intent state, and processing attempts.
- HubSpot: CRM business state, routing context, and sales tasks.

## Expected outcomes

Eligible accounts receive a controlled handoff. Duplicate events, existing handoffs, active deals, and unsafe or unresolved identities are handled without an additional automatic sales handoff. Business qualification and technical processing state remain separate.

## Review and acceptance

- [Scope and acceptance matrix](project-scope-and-acceptance.md) — intended requirements.
- [Implementation summary](implementation-summary.md) — recorded case-study implementation.
- [System architecture](../architecture/system-architecture.md)
- [Source-of-truth matrix](../architecture/source-of-truth-matrix.md)
- [Review notes and remaining verification](review-notes.md)
- [Recorded evidence](../evidence/)

This is a synthetic-data implementation case study, not a production deployment. Historical evidence does not establish that every requirement or later change has passed live regression testing.
