# Research: sources/perfetto/src/trace_processor/importers/proto/active_chrome_processes_tracker.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/active_chrome_processes_tracker.h`
- Purpose: declares tracker state and exported result type `ProcessWithDataLoss`.
- Key API: add metadata, add process descriptors, compute data-loss list, finalize into storage.
- State: per-process sets of metadata/descriptor timestamps plus global metadata timestamps.
- Study notes: structure reveals algorithm is purely timestamp/set based, not packet-sequence based.
