# Research: sources/perfetto/src/trace_processor/perfetto_sql/engine/perfetto_sql_connection_benchmark.cc

Source group: `group-007521-a0bbd1a3b053`
Grouped report: `Docs/researches/groups/group-007521-a0bbd1a3b053_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/perfetto_sql_connection_benchmark.cc`
Purpose: microbenchmarks for `PerfettoSqlConnection::Execute()` overhead and nested execution behavior.

- Important symbols:
  - `BM_Connection_Execute_TrivialSelect`: measures minimal dispatch cost for plain `SELECT 1`.
  - `BM_Connection_Execute_NestedFunction`: exercises re-entrant execution through a SQL-defined function.
  - `BM_Connection_Execute_PerfettoSqlExtension`: exercises the non-plain-SQLite path via `CREATE OR REPLACE PERFETTO TABLE`.
- Dependencies: Google Benchmark, `StringPool`, `SqlSource`, `PerfettoSqlConnection`.
- Integration role: protects performance-sensitive execution-stack/parser-path changes from regressions.
- Risks:
  - Benchmarks are narrow and synthetic; they do not cover include handling, macros, or shared database contention.
  - Copyright year `2026` indicates very recent addition; surrounding infra assumptions may still be settling.
- Study notes: comments explicitly tie these benchmarks to removal of an older fast path and to `SmallVector` depth behavior.
