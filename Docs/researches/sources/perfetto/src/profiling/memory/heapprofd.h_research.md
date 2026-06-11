# Research: sources/perfetto/src/profiling/memory/heapprofd.h

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/heapprofd.h`
- Purpose: trivial declaration header for `HeapprofdMain`.
- Important symbols: `int HeapprofdMain(int argc, char** argv);`
- Dependencies: none beyond namespace wrapping.
- Integration role: provides the callable entrypoint for whichever binary or launcher embeds heapprofd.
- Risks: none visible in this header.
- Study notes: all substantive daemon behavior lives in `heapprofd.cc`.
