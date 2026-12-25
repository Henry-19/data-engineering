---
name: data-engineering
description: >-
  Builds idempotent ETL/ELT pipelines, dbt models, schema contracts, and automated
  data-quality tests (not_null, unique, freshness). Use when designing data pipelines,
  warehouse transformations, or dbt tests.
license: MIT
compatibility: SQL warehouses, dbt, Python/Polars/DuckDB ETL pipelines
metadata:
  author: Henry
  version: "1.1.0"
  category: systems-and-backend
allowed-tools: read_file write_file edit_file run_command
---

# Data Engineering

## Overview

Ensures analytical and operational data pipelines are idempotent, schema-validated, lineage-tracked, and guarded by automated data-quality checks.

Follow `references/shared/git-policy.md` for commits, and see [eval-cases.md](references/eval-cases.md).

## When to Use

- **Use when:** Building ETL/ELT jobs, dbt SQL models, incremental backfills, or data-quality test suites.
- **NOT for:** Transactional OLTP app schemas alone (use `database-schema-architect`).

## Core Process

1. **Define Source-to-Target Contract:** Lock expected column types, nullability, primary keys, provenance/lineage metadata, and freshness SLAs before writing transforms.
2. **Design Idempotent Incremental Loads:** Use deterministic partition/merge keys (`MERGE` or delete+insert by partition) so re-running or backfilling any job produces identical row counts.
3. **Structure Layered Models (`staging -> intermediate -> mart`):** Cast types, normalize timezones (UTC), and deduplicate in `staging`; isolate joins in `intermediate`; keep business KPIs consistent in `mart`.
4. **Automate Data-Quality Gates:** Enforce `unique`, `not_null`, `accepted_values`, `relationships`, and source freshness checks before downstream publish.
5. **Verify Idempotency & Backfill:** Run the pipeline twice consecutively on sample/staging partitions and confirm identical counts with zero quality-test failures.

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Just `INSERT INTO` daily; we won't need to re-run." | Retries and backfills happen constantly; non-idempotent loads silently double-count metrics. |
| "Skip dbt/quality tests; the SQL ran without errors." | Valid SQL still produces duplicate keys, NULL joins, or stale partitions. |

## Red Flags

- Append-only `INSERT` without partition replacement or deduplication key.
- Missing `unique` / `not_null` assertions on mart primary keys.

## Verification

- [ ] Pipeline runs twice consecutively with identical row counts, and all data-quality tests pass ([eval-cases.md](references/eval-cases.md)).
