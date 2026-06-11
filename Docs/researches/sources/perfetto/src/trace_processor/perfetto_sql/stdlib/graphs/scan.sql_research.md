# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/graphs/scan.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/graphs/scan.sql`
Purpose: generic graph “scan” and aggregating-scan abstractions over intrinsic graph engines.

Important symbols/configuration: helper metasql macros (`_graph_scan_df_agg`, `_graph_scan_bind`, `_graph_scan_select`) drive tokenized column plumbing. `_graph_scan` and `_graph_aggregating_scan` serialize `step_query`/`agg_query` and feed `__intrinsic_graph_scan` / `__intrinsic_graph_aggregating_scan`.

Dependencies: relies on advanced Perfetto metasql intrinsics and bounded column-list size (hardcoded c1..c7).

Integration role: low-level programmable graph traversal/propagation foundation.

Risks/study notes: only up to seven scan/agg columns are wired; queries are stringified and executed by intrinsic machinery, so schema mismatches are easy to create and hard to debug.
