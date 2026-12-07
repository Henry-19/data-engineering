---
name: data-engineering
description: >-
  Builds idempotent ETL/ELT pipelines, dbt models, schema contracts, and automated
  data-quality tests (not_null, unique, freshness). Use when designing data pipelines,
  warehouse transformations, or dbt tests.
license: MIT
---

# Data Engineering

## Overview
Ensures analytical and operational data pipelines are idempotent, schema-validated, lineage-tracked, and guarded by automated data-quality checks.

## When to Use
- **Use when:** Building ETL/ELT jobs, dbt SQL models, incremental backfills, or data-quality test suites.
- **NOT for:** Transactional OLTP app schemas alone (use `database-schema-architect`).

## Core Process
1. **Define Source-to-Target Contract:** Lock expected column types, nullability, primary keys, and freshness SLAs (see `references/eval-cases.md`).
2. **Idempotent Incremental Loads:** Use deterministic partition/merge keys (`MERGE` / delete+insert by partition) so re-running any job never duplicates rows.
3. **Layered Modeling (`staging` -> `intermediate` -> `mart`):** Clean types and deduplicate in staging; keep business metrics consistent in marts.
4. **Automated Data Quality Gates:** Enforce `unique`, `not_null`, `accepted_values`, `relationships`, and freshness checks before downstream publish.

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Just `INSERT INTO` daily; we won't need to re-run." | Retries and backfills happen constantly; non-idempotent loads silently double-count revenue. |
| "Skip dbt/quality tests; the SQL ran without errors." | Valid SQL still produces duplicate keys, NULL joins, or stale partitions. |

## Red Flags

- Append-only `INSERT` without partition replacement or deduplication key.
- Missing `unique` / `not_null` assertions on mart primary keys.

## Verification

- [ ] Pipeline runs twice consecutively with identical row counts, and all data-quality tests pass (`references/eval-cases.md`).
