# Research: sources/perfetto/src/trace_processor/importers/common/process_tracker.cc

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/process_tracker.cc`
This is the central PID/TID/UPID/UTID lifecycle tracker. It reserves swapper rows in the constructor, supports thread/process creation and reuse (`StartNewThread`, `StartNewProcess*`, `GetOrCreate*`, `EndThread`), deferred association resolution across incomplete evidence, prioritized thread/process naming, trusted PID mapping, namespace-local PID/TID resolution, and final cleanup via `OnEventsFullyExtracted`. Dependencies span storage tables, `ArgsTracker`, `StatsTracker`, and machine-aware context; risks are inherent complexity around reuse/association ordering, plus post-extraction cleanup makes the tracker state intentionally ephemeral after import. Study note: many branches are about correctness under partial/out-of-order trace evidence, not just simple bookkeeping.
