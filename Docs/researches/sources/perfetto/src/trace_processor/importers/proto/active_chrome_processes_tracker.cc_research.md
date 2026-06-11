# Research: sources/perfetto/src/trace_processor/importers/proto/active_chrome_processes_tracker.cc

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/active_chrome_processes_tracker.cc`
- Purpose: infers Chrome process data loss by comparing active-process metadata timestamps with process descriptor timestamps.
- Key logic: `AddActiveProcessMetadata` records per-process and global reset moments; `GetProcessesWithDataLoss` looks for matching descriptors within ±200 ms windows; `OnEventsFullyExtracted` writes results to `experimental_missing_chrome_processes_table`.
- Dependencies/integration: uses storage table insertion and process IDs only; no direct parsing here.
- Risks/study notes: heuristic window is hardcoded and documented as approximate; last-loss tracking can only infer reliability boundaries from visible metadata cadence.
