# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/args_string_filter_null_test.sql

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/args_string_filter_null_test.sql`
Negative SQL test for NULL comparison semantics on `args.string_value`. It intentionally uses `= NULL`, `!= NULL`, ordering comparisons with `NULL`, and `GLOB NULL`, expecting no rows. Integration role is guarding against non-SQL-standard NULL handling bugs in query execution or generated schemas. Risk is that this enshrines silent-empty behavior rather than surfacing misuse. Study note: paired with `IS NULL`/`IS NOT NULL` tests elsewhere.
