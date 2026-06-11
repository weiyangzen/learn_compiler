# Research: sources/perfetto/src/trace_redaction/reduce_threads_in_process_trees_integrationtest.cc

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/trace_redaction/reduce_threads_in_process_trees_integrationtest.cc`
- Purpose: end-to-end test for process-tree reduction plus synthetic-thread insertion on a real trace.
- Setup: pipeline runs `FindPackageUid`, `CollectTimelineEvents`, `CollectSystemInfo`, `BuildSyntheticThreads`, `ReduceThreadsInProcessTrees`, and `AddSythThreadsToProcessTrees`.
- Assertions: helper functions decode all process-tree packets and collect pids/tids across the trace; tests check redacted counts and presence of target pid `7105` plus synthetic pid `4194305`.
- Risks/study notes: comments explicitly call out current duplication bugs/TODOs, where synthetic process and threads are inserted into every process-tree packet instead of once; tests currently lock in those repeated counts.
