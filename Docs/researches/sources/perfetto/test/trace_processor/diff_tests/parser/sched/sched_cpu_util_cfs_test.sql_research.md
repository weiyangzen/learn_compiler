# Research: sources/perfetto/test/trace_processor/diff_tests/parser/sched/sched_cpu_util_cfs_test.sql

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/sched/sched_cpu_util_cfs_test.sql`
- Purpose: reusable SQL for CPU util/capacity/number-running counters.
- Important symbols: `name GLOB "Cpu ? Cap" OR ... "Cpu ? Util" OR ... "Cpu ? Nr Running"`.
- Dependencies/integration: used by sched parser tests to validate emitted counter tracks.
- Risks/study notes: pattern only matches single-digit CPU IDs because of `?`; adequate for current fixtures, brittle for `Cpu 10`.
