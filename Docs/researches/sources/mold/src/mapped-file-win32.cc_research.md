# Research: sources/mold/src/mapped-file-win32.cc

Source group: `group-007380-f6ec1af6feeb`
Grouped report: `Docs/researches/groups/group-007380-f6ec1af6feeb_research.md`

## `sources/mold/src/mapped-file-win32.cc`
- Purpose: Windows implementation of the same `MappedFile` abstraction.
- Important symbols/configuration: `open_file_impl`, `MappedFile::unmap`, `close_fd`, `reopen_fd`. Uses `CreateFileA`, `CreateFileMapping(..., PAGE_READONLY)`, `MapViewOfFile(..., FILE_MAP_COPY)`.
- Dependencies: Windows HANDLE-based APIs and the `MappedFile` contract from `mold.h`.
- Integration role: provides platform-specific input mapping behavior while preserving the same higher-level `open_file`/`must_open_file` API used throughout the linker.
- Risks: on mapping/setup failure the function may return a partially initialized `MappedFile` plus `error`, again assuming caller fatal-exits. `unmap` closes `fd` only if it still equals a valid HANDLE, so handle-state transitions matter.
- Study notes: the mapping is copy-on-write (`FILE_MAP_COPY`), matching the Unix private writable map semantics.
