# Implementation Review Notes

This document distinguishes the original recorded validation from the current public export. The acceptance matrix is a requirements baseline, not a claim that every scenario passed.

## Verification boundary

The repository quality workflow checks JSON syntax, local Markdown references and prohibited file extensions. It does not execute n8n, PostgreSQL or HubSpot integration tests. Screenshots are historical evidence. The exported workflow is inactive and requires environment-specific credentials and configuration.

## Known reliability gaps

- Event deduplication and a completed-handoff guard do not ensure exactly-once CRM task creation. A crash after creating a task but before finalizing CRM state, concurrent events for one account, or an ambiguous write response can create inconsistent outcomes. A durable handoff key, serialized account-level processing, and destination read-back/reconciliation are needed before safe retry can be guaranteed.
- The identity fallback and first-seen workspace paths need fresh regression testing. The original export relies on cached context and an existing account signal state row; a fresh database is not yet a demonstrated turnkey deployment.
- Explicit suppression/internal-account rules, full geographic coverage and SLA tracking in the requirements need separate implementation/verification evidence. Task due dates and actual Sales follow-up SLAs are not equivalent.
- Deal association pagination and incomplete/unknown deal-status responses require fail-closed handling before production use.
- The SQL integrity test is a negative FK probe, not a full database test suite. Run it only against a disposable test database.

## Independent outcome verification: candidate scenarios

These are proposed checks, not features of an implemented independent monitoring service.

| Trigger / condition | Expected outcome | Evidence |
| --- | --- | --- |
| Eligible account and no blocker | One intended sales task with correct company/contact associations; CRM handoff completed | HubSpot task/associations and company properties, correlated with PostgreSQL attempt |
| Active deal, existing handoff or non-eligible qualification | No new equivalent sales task | CRM deal/task state and decision trace |
| Partial write or ambiguous response | Incomplete or uncertain outcome surfaced; no blind retry | Destination read-back and durable attempt evidence |
| Workflow completion with missing destination state | Outcome violation after a configured grace period | Independent destination query and correlated event/attempt |

A verification deadline, correlation key and allowed exceptions must be defined before these become executable contracts. Use synthetic data and a read-only verifier first.
