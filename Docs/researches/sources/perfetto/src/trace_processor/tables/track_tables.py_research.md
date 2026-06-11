# Research: sources/perfetto/src/trace_processor/tables/track_tables.py

Source group: `group-007537-e6adf2c8c22a`
Grouped report: `Docs/researches/groups/group-007537-e6adf2c8c22a_research.md`

## `sources/perfetto/src/trace_processor/tables/track_tables.py`
Purpose: declares the core track registry table used by slices, counters, and other event families. Important symbols: `TRACK_TABLE` columns cover human name, hierarchy (`parent_id`), source/dimension arg sets, machine, track type, track grouping, event type, counter unit, and optional owning thread/process IDs. Dependencies: references `MACHINE_TABLE`, `THREAD_TABLE`, and `PROCESS_TABLE`. Integration role: central indirection layer that lets heterogeneous time-series events share a common placement model. Risks/study notes: there is no `WrappingSqlView` here, implying this is an intrinsic backing table rather than necessarily the final public shape; several columns are high-perf SQL fields, so this table is on hot query paths.
