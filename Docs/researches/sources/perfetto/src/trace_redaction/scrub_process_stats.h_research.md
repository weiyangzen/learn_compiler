# Research: sources/perfetto/src/trace_redaction/scrub_process_stats.h

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/trace_redaction/scrub_process_stats.h`
- Purpose: declares the `ScrubProcessStats` transform.
- Important symbols: `emplace_filter` installs the `PidFilter` implementation; private helpers split packet-level and process-entry-level work.
- Dependencies: pulls `PidFilter` indirectly from `redact_sched_events.h`, plus `trace_redaction_framework.h`.
- Integration role: reusable filter-only primitive for process stats, with no comm/pid rewriting support.
- Study notes/risk: like other transforms, correct setup depends on caller installing `filter_`; header comments do not restate that invariant.
