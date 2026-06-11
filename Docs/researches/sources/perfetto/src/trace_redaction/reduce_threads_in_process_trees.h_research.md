# Research: sources/perfetto/src/trace_redaction/reduce_threads_in_process_trees.h

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/trace_redaction/reduce_threads_in_process_trees.h`
- Purpose: declares the simple `ReduceThreadsInProcessTrees` transform primitive.
- Dependencies: only needs `trace_redaction_framework.h` and `base::Status`.
- Integration role: intentionally minimal API because all policy comes from `Context.package_uid` and `Context.timeline`.
- Study notes/risk: no configurable filter/modifier hooks here; if alternative inclusion policies are needed, this class would require extension or replacement.
