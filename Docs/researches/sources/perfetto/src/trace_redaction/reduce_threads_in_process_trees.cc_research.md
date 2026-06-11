# Research: sources/perfetto/src/trace_redaction/reduce_threads_in_process_trees.cc

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/trace_redaction/reduce_threads_in_process_trees.cc`
- Purpose: trims `ProcessTree` packets down to processes/threads connected to the target package, leaving unrelated non-process-tree packet fields unchanged.
- Key flow: local helpers decode process/thread records and query `timeline.PidConnectsToUid(ts, pid_or_tid, package)`; `Transform` requires `package_uid` and `timeline`, reads packet timestamp, copies only matching `processes`/`threads`, and passes all other process-tree fields through.
- Dependencies/integration: uses pbzero `ProcessTree` decoders and is typically paired with `AddSythThreadsToProcessTrees` so reduced process trees still include synthetic CPU carrier threads.
- Risks/study notes: helper name typo `ShoudCopyThreadToProcessTree` is cosmetic only; process and thread selection is timestamp-sensitive and assumes upstream integrity verification guaranteed packet timestamps.
