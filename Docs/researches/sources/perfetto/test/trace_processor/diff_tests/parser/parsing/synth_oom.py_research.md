# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/synth_oom.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/synth_oom.py`
Synthetic OOM/RSS trace generator for two processes with interleaved RSS file/anon updates and `oom_score_adj` changes. It builds the fixture consumed by `oom_query_test.sql`. Dependencies are `synth_common` helpers for `rss_stat` and `oom_score_update`. Integration role is controlled coverage for rolling OOM bucket aggregation. Risk: timestamps intentionally collide and interleave across processes, so any ordering changes affect downstream spans.
