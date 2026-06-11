# Research: sources/perfetto/include/perfetto/ext/base/pipe.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/pipe.h`
Purpose: simple RAII holder for a pipe’s read/write ends. Important symbols: `Pipe::Create`, `Flags` for blocking/nonblocking creation, and `ScopedPlatformHandle rd/wr`. Integration role: used by subprocess and other IPC helpers. Risk/study: available flag variants differ by platform; actual semantics come from implementation not shown here.
