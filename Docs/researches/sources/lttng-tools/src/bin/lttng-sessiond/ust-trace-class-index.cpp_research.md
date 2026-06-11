# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class-index.cpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class-index.cpp`
- Purpose: implements a thread-safe lookup index from consumer-request keys to `trace_class` shared pointers.
- Important symbols: separate maps for per-UID and per-PID flows, each guarded by `_mutex`; `add_*`, `remove_*`, and `find_*` methods are direct lock-and-map operations.
- Dependencies/integration: used to resolve metadata requests without taking broader session locks.
- Risks/study notes: simple overwrite semantics mean duplicate registration replaces previous entries; shared ownership in the maps prevents immediate destruction while a lookup result is in use.
