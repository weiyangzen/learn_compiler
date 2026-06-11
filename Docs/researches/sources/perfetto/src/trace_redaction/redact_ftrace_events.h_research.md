# Research: sources/perfetto/src/trace_redaction/redact_ftrace_events.h

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/redact_ftrace_events.h`
- Purpose: declares reusable ftrace-event filtering/modification transform and two concrete event filters.
- Important symbols: `FilterFtraceUsingSuspendResume`, `FilterRss`, `RedactFtraceEvents`, `emplace_ftrace_filter`, `emplace_post_filter_modifier`.
- Dependencies: ftrace bundle pbzero, `redact_sched_events.h`, `trace_redaction_framework.h`.
- Integration role: configurable redaction primitive for event-level ftrace cleanup.
- Risks/study notes: comments emphasize only one filter and one modifier are supported at a time, so composition requires wrapper filters/modifiers or multiple transform passes.
