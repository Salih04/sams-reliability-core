# SAMS — reliability evidence

SAMS is a platform where AI agents write and review code and a person approves the result. It is a private project built by two people. This repository is the public part: it states the failure cases the system has to survive (a dropped connection, two people deciding at once, a reused refresh token), the tests that were run against them, and what those tests do not prove. It contains no application code, so nothing here can be run.

```mermaid
flowchart LR
    P["Private SAMS code<br/>(not published)"] -->|"tested in GitHub Actions<br/>4 Oct 2026"| R["Recorded results<br/>results/CI_2026-10-04.md"]
    P -->|"reduced to contracts"| C["Failure contracts<br/>docs/ARCHITECTURE.md"]
    C --> V["Test scenarios<br/>docs/VERIFICATION.md"]
    R --> V
    V --> L["What the tests do not show<br/>docs/LIMITATIONS.md"]
```

This repository is a curated public evidence package derived from the private SAMS project. It documents selected reliability mechanisms and their verification while intentionally omitting production implementation, product surface, and security-sensitive internals.

Public examples, if added, may be simplified reference implementations. The private application contains the full production system. This package does not grant access to that source code.

SAMS is a private, multi-tenant system for durable LLM agent workflows. The engineering evidence here covers resumable event delivery, concurrent human decisions, fail-closed tenant boundaries, single-use refresh tokens, and workflow recovery. The [architecture](docs/ARCHITECTURE.md) explains the trust and durability boundaries; [verification](docs/VERIFICATION.md) lists the failure scenarios and observed results; [limitations](docs/LIMITATIONS.md) defines what those results do not prove.

## Evidence at a glance

| Concern | Publicly stated guarantee | Evidence boundary |
| --- | --- | --- |
| Event resume | A client receives a complete missed interval or an explicit gap | Private implementation; recorded Redis integration tests |
| Replay to live | A reconnecting client does not silently skip or duplicate events at handoff | Private implementation; recorded real-Redis race test and negative control |
| Approval race | A human decision and a deadline settle to one durable outcome | Private implementation; recorded PostgreSQL race tests |
| Lost workflow signal | The durable decision can be recovered without a delivered wake-up signal | Private implementation; recorded Temporal dev-server test |
| Refresh reuse | A refresh token is single-use and reuse revokes its session family | Private implementation; recorded PostgreSQL and unit tests |
| Tenant boundary | Ownership comes from trusted stored state; unresolved ownership fails closed | Private implementation; recorded Redis/PostgreSQL and unit tests |

The original full-code extract passed 543 unit tests (3 tests requiring the complete application were deselected) and 25 integration checks in GitHub Actions on 4 October 2026. The integration job used Redis 7, PostgreSQL 16, and a Temporal development server. These are **historical results for the prior private implementation snapshot**, not a test run of this reduced evidence package. See [the provenance record](results/CI_2026-10-04.md).

This project has not served production traffic and has not been load-tested. Temporal was tested on a development server. See all [limitations](docs/LIMITATIONS.md).

## How to read this repository

1. Start with the table above. Each row is one claim and says where its evidence comes from.
2. Read [the architecture and failure contracts](docs/ARCHITECTURE.md). They say what must happen when something goes wrong, without showing how the private code does it.
3. Read [the verification matrix](docs/VERIFICATION.md) and [the CI record](results/CI_2026-10-04.md). They list which test covered which contract and what it reported. The tests are not in this repository and cannot be re-run from it.
4. Read [the limitations](docs/LIMITATIONS.md) last, and weigh the claims against them.

## Authorship and AI Use

SAMS is a two-person project, and Salih Camcı is one of the two.\
Salih is responsible for architecture decisions, technical requirements, code review, and acceptance criteria.\
Salih designed cursor-based event replay and the replay-to-live handoff, Temporal workflows with restart-durable approval steps, and organization-scoped tenant isolation.\
AI coding agents were used as implementation tools.\
Salih reviews changes and requires automated tests, including integration tests where applicable, before accepting them.

All rights reserved. No licence is granted.
