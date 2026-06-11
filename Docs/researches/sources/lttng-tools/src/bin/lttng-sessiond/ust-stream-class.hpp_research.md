# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-stream-class.hpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-stream-class.hpp`
- Purpose: declares the UST specialization of `trace::stream_class`.
- Important symbols: constructor wires buffer-allocation policy, ABI, default clock class, and two callbacks; `add_event()`, `event_context()` setter/getter, registration state, public LFHT/RCU fields, and event-id counter.
- Dependencies/integration: embedded in `ust::trace_class`; public hash-table members are used by registry destruction code and RCU helpers.
- Risks/study notes: class is deliberately immobile due to embedded hash/RCU members and callback-owned state; comments state `_events` requires RCU read-side protection.
