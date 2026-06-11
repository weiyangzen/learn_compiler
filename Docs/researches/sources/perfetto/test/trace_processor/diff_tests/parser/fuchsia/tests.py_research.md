# Research: sources/perfetto/test/trace_processor/diff_tests/parser/fuchsia/tests.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/fuchsia/tests.py`
Purpose: broad Fuchsia parser smoke suite covering scheduler rows, nested slices, instants, counters, flows, track metadata, args typing, and the critical-path helper. Important tables include `sched`, `slice`, `counters`, `flow`, `track`, and `args`; fixtures include multiple `.fxt` traces with different stress patterns. Dependencies are external golden outputs for the critical-path query. Study note: this file mixes low-level import checks with module-level analysis checks, so failures can come from either parser or SQL-layer regressions.
