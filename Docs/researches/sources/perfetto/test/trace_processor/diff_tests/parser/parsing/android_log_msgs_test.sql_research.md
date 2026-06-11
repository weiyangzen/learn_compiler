# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/android_log_msgs_test.sql

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/android_log_msgs_test.sql`
Creates small views over `android_logs` to exercise grouping, ordering, case-varied wakelock message matching, and message passthrough. The final result unions top tags, bottom tags, wakelock-tag counts, and sample messages separated by sentinel rows. Integration role is richer validation of text-search behavior than the count query. Risk: output order depends on aggregate ordering and could be brittle if trace contents or SQLite tie behavior change.
