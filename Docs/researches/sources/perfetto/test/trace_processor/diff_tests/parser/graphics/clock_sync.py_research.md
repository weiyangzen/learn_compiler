# Research: sources/perfetto/test/trace_processor/diff_tests/parser/graphics/clock_sync.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/graphics/clock_sync.py`
Purpose: synthetic trace for clock-domain synchronization behavior using GPU counters as a simple packet type. Important configuration is the mix of built-in clocks (`CLOCK_MONOTONIC`, `CLOCK_BOOTTIME`), global custom clocks, sequence-scoped clocks, and per-sequence default `timestamp_clock_id`; the comments spell out the intended conversion math. Dependency is `synth_common`. Study note: this fixture is specifically about import-time timestamp translation, not counter semantics.
