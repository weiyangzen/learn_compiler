# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/tests_traced_stats.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/tests_traced_stats.py`
Tests trace-service statistics around packet loss and dropped incremental sequences. It synthesizes multiple `trusted_packet_sequence_id` streams with `previous_packet_dropped`, `first_packet_on_sequence`, and sequence flags, then verifies derived `stats` rows keyed by buffer index. Integration role is parser-side observability of transport loss. Risk: semantics are nontrivial because buffer mapping comes from `trace_stats.writer_stats`; missing or mismatched writer stats could change results.
