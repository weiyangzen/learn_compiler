# Research: sources/perfetto/python/perfetto/trace_data_checks.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/perfetto/trace_data_checks.py`
Purpose: auto-generated registry of SQL presence checks for important Perfetto stdlib modules/tables.

Important symbols/configuration: `check_to_query(check)` wraps a probe into `SELECT EXISTS(... LIMIT 1) AS has_data`. `MODULE_DATA_CHECK_SQL` maps module names to coarse presence queries; `TABLE_DATA_CHECK_SQL` provides finer per-table probes for modules where one module-level check is too broad.

Dependencies/integration: pure data module; intended for trace-processor/stdlib tooling that wants to quickly detect whether trace data needed by a module exists.

Risks/study notes: queries are string literals with hard-coded table/view names, so schema drift or renamed intrinsic views will silently stale this file until regeneration. Because it is generated, local edits are expected to be overwritten.
