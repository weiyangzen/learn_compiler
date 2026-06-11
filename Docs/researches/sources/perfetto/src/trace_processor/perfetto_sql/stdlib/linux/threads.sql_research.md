# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/threads.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/threads.sql`
Purpose: identify Linux kernel threads as processes rooted at PID 2.

Important symbols/configuration: `linux_kernel_threads` builds `pid_2` and its direct children (`parent_pid_2`), unions them, and joins `thread` to expose both process and thread metadata.

Dependencies: `process`, `thread`.

Integration role: convenience table for kernel-thread filtering.

Risks/study notes: only PID 2 and direct children are included; if a trace models kernel threads differently, this heuristic may miss some.
