# Research: sources/perfetto/src/trace_redaction/filter_sched_waking_events_integrationtest.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/filter_sched_waking_events_integrationtest.cc`
- Purpose: end-to-end validation that sched-waking events are retained only for package-connected threads in a real trace.
- Important symbols: redactor setup with `FindPackageUid`, `CollectTimelineEvents`, `RedactSchedEvents`, `ClearComms`, `ConnectedToPackage`; expected pid/name map.
- Dependencies: integration fixture, pbzero trace/ftrace decoders, flat hash map.
- Integration role: exercises timeline-based wake-target filtering plus comm clearing on realistic data.
- Risks/study notes: test only asserts waking target pid membership, not comm redaction details.
