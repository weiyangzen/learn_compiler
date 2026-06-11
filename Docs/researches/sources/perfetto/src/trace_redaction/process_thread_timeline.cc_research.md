# Research: sources/perfetto/src/trace_redaction/process_thread_timeline.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/process_thread_timeline.cc`
- Purpose: maintains pid-scoped open/close event history and answers package-connectivity and active-span queries.
- Important symbols: `Append`, `Sort`, `GetOpeningEvent`, `PidConnectsToUid`, `QueryLeftMax`, `kMaxSearchDepth`.
- Dependencies: only STL and Perfetto logging.
- Integration role: central lookup structure used by many redaction decisions (`ConnectedToPackage`, frame cookies, comm clearing, thread merging, perf pruning).
- Risks/study notes: events are sorted only by pid, not time; within a pid island, queries linearly scan for best timestamp; parent-walk connectivity is bounded by `kMaxSearchDepth=10`, so deep ancestry chains can fail closed.
