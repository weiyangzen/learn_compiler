# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/android_log_counts_test.sql

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/android_log_counts_test.sql`
Aggregate query over `android_logs` for count-based smoke/regression checks. It tests total rows, priority filters, tag matching, wildcard tag/message matches, and timestamp range predicates. Integration role is verifying parsed log table usability and SQL semantics on imported Android log traces. Risk is mainly data-fixture sensitivity; query logic itself is straightforward.
