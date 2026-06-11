# Research: sources/perfetto/src/trace_redaction/filter_sched_waking_events_unittest.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/filter_sched_waking_events_unittest.cc`
- Purpose: unit-tests sched-waking filtering preconditions and wake-event retention/drop decisions.
- Important symbols: helper constructors for sched_switch and sched_waking events; tests for null packet, missing timeline/package, included/excluded wake target.
- Dependencies: `RedactSchedEvents`, generated ftrace/trace protos, `ProcessThreadTimeline`.
- Integration role: documents that non-waking events pass through untouched while sched-waking is filtered by target-package connectivity.
- Risks/study notes: setup uses both modifier and waking-filter; some comments are inconsistent (“Do not keep the packet” while describing target relationships), so the assertions matter more than prose.
