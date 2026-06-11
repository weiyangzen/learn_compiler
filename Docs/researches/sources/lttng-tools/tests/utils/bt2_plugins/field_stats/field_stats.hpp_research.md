# Research: sources/lttng-tools/tests/utils/bt2_plugins/field_stats/field_stats.hpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/utils/bt2_plugins/field_stats/field_stats.hpp`
- Purpose: declares the BT2 sink component entry points for field statistics.
- Important symbols: initialize/finalize, graph-configured, and consume methods.
- Dependencies: `babeltrace2/babeltrace.h`.
- Integration role: interface consumed by plugin registration code.
- Risks/study notes: purely declarative; its value is in preserving the expected BT2 hook signatures.
