# Research: sources/perfetto/src/base/metatrace_unittest.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/metatrace_unittest.cc`
- Purpose: exercises tag filtering, iterator/read semantics, overrun handling, interleaved reads/writes, and thread races.
- Important symbols: fixture `MetatraceTest`, mocked `ReadCallback`.
- Dependencies: `TestTaskRunner`, threads, atomics, metatrace public API.
- Integration role: main specification for metatrace buffering semantics, especially partial draining and asynchronous read scheduling.
- Risks/coverage gaps: depends on internal iterator details and benign-race annotations; timing-sensitive tests may be brittle on slow/weakly ordered environments.
- Study notes: tests explicitly verify timestamps spanning two days and 32-bit thread IDs, showing packed record fields support those ranges.
