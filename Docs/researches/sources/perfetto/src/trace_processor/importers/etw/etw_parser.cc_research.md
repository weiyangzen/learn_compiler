# Research: sources/perfetto/src/trace_processor/importers/etw/etw_parser.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etw/etw_parser.cc`
Purpose: main ETW event parser for scheduling, ready-thread, meminfo, file I/O, and disk I/O events. It decodes `EtwTraceEvent`, normalizes anonymized thread IDs, updates thread/process state, emits counters via `TrackTracker`/`EventTracker`, and delegates file/disk subparsing.
Integration: central ETW semantic ingestion stage after tokenization. Risks/study notes: `ParseMemInfo` interns many counter tracks dynamically, including per-priority standby/repurposed names; scheduling logic tracks pending slices per CPU and increments stats on invalid/mismatched task-state data.
