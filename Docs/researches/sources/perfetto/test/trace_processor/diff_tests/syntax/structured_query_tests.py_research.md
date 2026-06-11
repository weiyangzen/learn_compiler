# Research: sources/perfetto/test/trace_processor/diff_tests/syntax/structured_query_tests.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/syntax/structured_query_tests.py`
Purpose: validates the `StructuredQuery` harness path that executes textproto-defined query specs by `query_id`. Important symbols are `StructuredQuery(...)`, `spec_file=DataPath(...)`, inline `spec_textproto`, and multiple-query selection by ID. Dependencies are inline synthetic scheduler traces, spec files such as `structured_query_simple.textproto`, and the structured-query execution machinery. Integration role is to prove that structured query specs can be loaded from files or text, filtered by ID, and translated into executable SQL. Risks/study notes: tests are intentionally small and SQL-based, so they mainly validate spec plumbing rather than advanced query-plan features.
