# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/rss_stat_mm_id.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/rss_stat_mm_id.py`
RSS fixture with `mm_id` and `curr` semantics. It demonstrates that `curr=false` events are dropped until a matching `curr=true` establishes ownership, after which cross-thread modifications can be attributed via `mm_id`. Integration role is the baseline contract for modern RSS attribution. Risk: ownership bootstrap and drop rules are subtle; regressions here will skew process memory histories.
