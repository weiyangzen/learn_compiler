# Research: sources/lttng-tools/tests/utils/bt2_plugins/event_name/event_name.hpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/utils/bt2_plugins/event_name/event_name.hpp`
- Purpose: declares the BT2 filter component entry points implemented in `event_name.cpp`.
- Important symbols: initialize/finalize hooks, message iterator initialize/finalize/next hooks.
- Dependencies: `babeltrace2/babeltrace.h`.
- Integration role: plugin registration surface consumed by `lttngtest-plugin.cpp`.
- Risks/study notes: header is thin and ABI-oriented; signature mismatches against BT2 macros would break component registration.
