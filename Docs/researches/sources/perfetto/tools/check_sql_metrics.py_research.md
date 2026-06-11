# Research: sources/perfetto/tools/check_sql_metrics.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/tools/check_sql_metrics.py`
Purpose: lint tool for SQL metrics files enforcing replay-safe DDL and banned patterns. Important symbols are `CREATE_TABLE_ALLOWLIST`, `check_if_create_table_allowlisted`, `match_create_table_pattern_to_dict`, `check`, and imports from `python.generators.sql_processing.utils` for regex patterns and banned-word checks. Dependencies are the SQL-processing utility module and the metrics SQL tree under `src/trace_processor/metrics/sql`. Integration role: presubmit/static validation that metrics use `DROP` before `CREATE`, avoid deprecated `CREATE TABLE`, and use `CREATE OR REPLACE PERFETTO FUNCTION/MACRO`. Risks: regex-based SQL inspection can miss edge cases or mis-handle unusual formatting/comments; allowlist keys depend on normalized relative paths.
