# Research: sources/perfetto/src/trace_redaction/collect_timeline_events.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/collect_timeline_events.cc`
- Purpose: converts process-tree and selected ftrace lifecycle events into `ProcessThreadTimeline` open/close events.
- Important symbols: local `MarkOpen/MarkClose`, `AppendEvents` overloads, `CollectTimelineEvents::Begin/Collect/End`.
- Dependencies: `ProcessThreadTimeline`, `NormalizeUid`, pbzero `ProcessTree`, `FtraceEventBundle`, `SchedProcessFreeFtraceEvent`, `TaskNewtaskFtraceEvent`.
- Integration role: foundational collector for pid-to-package connectivity queries used across many filters/modifiers.
- Risks/study notes: process-tree packets are treated as “already existed by packet timestamp”; only `task_newtask` and `sched_process_free` alter lifetimes from ftrace; sorting is mandatory before reads.
