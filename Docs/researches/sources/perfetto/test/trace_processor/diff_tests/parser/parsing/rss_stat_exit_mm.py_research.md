# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/rss_stat_exit_mm.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/rss_stat_exit_mm.py`
Synthetic trace for exit-path `rss_stat` events where `curr=false` despite belonging to the exiting thread’s own mm. It emits live, exit-time, and post-free events for one process and documents the kernel rationale in comments. Integration role is a targeted regression for teardown attribution, likely newer logic given the 2026 copyright header. Risk: parser must distinguish legitimate exit-time `curr=false` from cross-thread reclaim events.
