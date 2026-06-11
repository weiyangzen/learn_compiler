# Research: sources/perfetto/src/trace_redaction/process_thread_timeline_unittest.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/process_thread_timeline_unittest.cc`
- Purpose: unit-tests timeline queries for reused pids, zero-duration lifetimes, and direct/indirect uid connectivity.
- Important symbols: `QueryLeftMax` span tests, `PidConnectsToUid` tests.
- Dependencies: gtest only.
- Integration role: establishes the exact interval semantics used everywhere else, especially inclusive close-time behavior and parent traversal.
- Risks/study notes: strong spec-level coverage; does not test `kMaxSearchDepth` exhaustion.
