# Research: sources/perfetto/src/trace_redaction/filter_task_rename_integrationtest.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/filter_task_rename_integrationtest.cc`
- Purpose: integration test that task-rename ftrace events not connected to the target package are removed.
- Important symbols: redactor setup with `FindPackageUid`, `CollectTimelineEvents`, `RedactProcessEvents`, `ConnectedToPackage`, `DoNothing`; `GetRenamedPids`.
- Dependencies: integration fixture, pbzero trace/ftrace decoders.
- Integration role: confirms process-event redaction composes correctly with timeline-based membership.
- Risks/study notes: test expects all rename events disappear for the sample trace, so it validates a strict-case trace rather than mixed retention.
