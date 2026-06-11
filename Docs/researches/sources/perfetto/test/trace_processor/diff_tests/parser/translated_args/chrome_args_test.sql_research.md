# Research: sources/perfetto/test/trace_processor/diff_tests/parser/translated_args/chrome_args_test.sql

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/translated_args/chrome_args_test.sql`
- Purpose: reusable SQL for translated-argument tests.
- Important symbols: `SELECT flat_key, key, int_value, string_value FROM args ORDER BY key, display_value, arg_set_id`.
- Dependencies/integration: shared by multiple translated-args tests.
- Risks/study notes: purely presentation-oriented; validates translation output as flattened `args` rows.
