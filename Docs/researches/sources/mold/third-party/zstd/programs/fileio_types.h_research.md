# Research: sources/mold/third-party/zstd/programs/fileio_types.h

Source group: `group-007448-65a0c6593dba`
Grouped report: `Docs/researches/groups/group-007448-65a0c6593dba_research.md`

## `sources/mold/third-party/zstd/programs/fileio_types.h`
- Purpose: shared type definitions for file IO preferences, display settings, compression format selection, and dictionary buffer ownership.
- Important symbols/configuration: `FIO_display_prefs_t` controls verbosity/progress policy; `FIO_compressionType_t` selects zstd/gzip/xz/lzma/lz4; `FIO_prefs_t` aggregates algorithm flags, IO behavior, resource limits, patch-from mode, pass-through behavior, and dict mmap policy; `FIO_Dict_t` tracks dictionary buffer pointer/size/type and a Windows handle when mmapped.
- Dependencies: requires static-linking-only zstd enums and parameter types.
- Integration role: shared configuration schema consumed by `fileio.h`, `fileio.c`, and `fileio_asyncio.*`.
- Risks: `FIO_prefs_t` mixes algorithmic, IO, and resource concerns into one mutable struct, so invalid combinations are possible and are policed later by runtime checks rather than by type structure.
- Study notes: this file is the best compact overview of all runtime knobs exposed by the CLI-side file processing code.
