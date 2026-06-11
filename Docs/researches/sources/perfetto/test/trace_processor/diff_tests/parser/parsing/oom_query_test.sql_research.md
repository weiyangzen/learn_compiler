# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/oom_query_test.sql

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/oom_query_test.sql`
Complex OOM/RSS analysis query. It derives `file_rss`, `anon_rss`, and `oom_adj` views from process counters, joins them with `span_join`, computes per-oom-bucket RSS, then turns absolute values into diffs and finally into global rolling sums. Integration role is both a metric-like example and regression for span/window behavior on memory counters. Risk is high SQL complexity: multiple windows, zero-duration filtering, and category thresholds (`<0`, `<=0`, `<20`, `<700`, `<900`) are easy to regress.
