# Research: sources/perfetto/python/test/stdlib_unittest.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/test/stdlib_unittest.py`
Purpose: parser-level tests for Perfetto SQL stdlib documentation and naming conventions.

Important symbols/configuration: imports `Arg` and `parse_file` from `python.generators.sql_processing.docs_parse`; validates prefix rules, multiline comments, schema docs, function/macro docs, and bans on `CREATE OR REPLACE`.

Dependencies/integration: this is a consumer of the SQL docs parser rather than the trace processor runtime.

Risks/study notes: strong rule-focused coverage; failures here indicate stdlib documentation contract changes, not runtime regressions.
