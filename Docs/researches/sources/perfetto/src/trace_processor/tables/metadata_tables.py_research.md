# Research: sources/perfetto/src/trace_processor/tables/metadata_tables.py

Source group: `group-007537-e6adf2c8c22a`
Grouped report: `Docs/researches/groups/group-007537-e6adf2c8c22a_research.md`

## `sources/perfetto/src/trace_processor/tables/metadata_tables.py`
Purpose: the main shared schema module for machine, process/thread identity, raw args, files, stats, metadata, and assorted low-level event tables. Important symbols: `MACHINE_TABLE`, `PROCESS_TABLE`, `THREAD_TABLE`, `CPU_TABLE`, `GPU_TABLE`, `ARG_TABLE`, `TRACE_FILE_TABLE`, `STATS_TABLE`, `METADATA_TABLE`, `FTRACE_EVENT_TABLE`, and others; notable patterns are `Alias` columns (`upid`, `utid`), `SqlAccess.HIGH_PERF` on hot query fields, `WrappingSqlView` on public views, and many `joinable` docs for args/process relationships. Dependencies: internal cross-links are extensive, especially process/thread/cpu/machine/file foreign keys; several tables are foundational for other schema files. Integration role: this is the central identity/metadata backbone for the trace processor database. Risks/study notes: some tables still have empty docs, there is overlap in responsibility with `etm_tables.py`’s file metadata, and correct use depends on understanding the distinction between stable monotonic IDs (`upid`/`utid`) and recycled OS IDs (`pid`/`tid`).
