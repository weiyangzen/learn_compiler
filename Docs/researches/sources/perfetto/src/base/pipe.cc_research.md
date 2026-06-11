# Research: sources/perfetto/src/base/pipe.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/pipe.cc`
- Purpose: cross-platform anonymous pipe creation wrapper with optional nonblocking endpoints.
- Important symbols: `Pipe::Create`, `rd`, `wr`, `Flags` (`kBothBlock`, `kBothNonBlock`, etc.).
- Dependencies: `pipe`/`fcntl` on Unix, `CreatePipe` on Windows, `ScopedPlatformHandle`, build flags, logging checks.
- Integration role: utility for intra-process signaling and I/O abstractions elsewhere in base/runtime code.
- Risks: Windows supports only blocking mode here; nonblocking configuration is Unix-only. Error handling is fatal rather than status-returning.
- Study notes: Unix path also sets `FD_CLOEXEC` on both ends.
