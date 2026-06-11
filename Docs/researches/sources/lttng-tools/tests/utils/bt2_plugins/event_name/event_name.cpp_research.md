# Research: sources/lttng-tools/tests/utils/bt2_plugins/event_name/event_name.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/utils/bt2_plugins/event_name/event_name.cpp`
- Purpose: implements a Babeltrace 2 filter component that passes through only events whose names are listed in the `names` parameter.
- Important symbols: `event_name_set`, `event_name_filter`, `event_name_iterator_data`, `event_name_initialize/finalize`, `event_name_message_iterator_initialize/next/finalize`, `message_passes()`.
- Dependencies: BT2 component/message APIs, local RAII helpers, `unordered_set<string>`, `random_access_container_wrapper`.
- Integration role: provides a test-suite plugin for downstream graph tests where event-name filtering must be deterministic and scriptable.
- Risks/study notes: non-event messages always pass through; event messages with null event-class names are dropped. `next()` loops until at least one downstream message survives filtering, so upstream END/ERROR behavior matters for avoiding starvation.
