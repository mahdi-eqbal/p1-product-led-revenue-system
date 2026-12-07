# Implementation Review Notes

This document distinguishes the original recorded validation from the current public export. The acceptance matrix is a requirements baseline, not a claim that every scenario passed.

## Verification boundary

The repository quality workflow checks JSON syntax, local Markdown references and prohibited file extensions. It does not execute n8n, PostgreSQL or HubSpot integration tests. Screenshots are historical evidence. The exported workflow is inactive and requires environment-specific credentials and configuration.

## Static-review corrections on main

- Added an explicit automatic-handoff eligibility gate and a terminal non-handoff attempt path. Moderate-fit high/commercial intent now requires review; weak fit is not qualified. Routing segment boundaries now match the documented 20–199 / 200–999 policy.
- Replaced fixture-specific task subject and body with the current account and routing context.
- Empty deal lists bypass the batch request. Paginated, incomplete, oversized, or unknown-status deal results stop automatic handoff rather than assuming no active deal. This is a conservative stop, not a fully implemented pagination or recovery mechanism.

These changes are statically reviewed, not yet live-regression-tested.

## Known reliability gaps

- Event deduplication and a completed-handoff guard do not ensure exactly-once CRM task creation. A crash after creating a task but before finalizing CRM state, concurrent events for one account, or an ambiguous write response can create inconsistent outcomes. A durable handoff key, serialized account-level processing, and destination read-back/reconciliation are needed before safe retry can be guaranteed.
- The identity fallback and first-seen workspace paths need fresh regression testing. The original export relies on cached context and an existing account signal state row; a fresh database is not yet a demonstrated turnkey deployment.
- Explicit suppression/internal-account rules, full geographic coverage and SLA tracking in the requirements need separate implementation/verification evidence. Task due dates and actual Sales follow-up SLAs are not equivalent.
- Deal association pagination is not implemented; incomplete results now stop the handoff. A structured failure-state update and complete paginated traversal are still required before production use.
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
