# Research: sources/mold/src/output-file-unix.cc

Source group: `group-007380-f6ec1af6feeb`
Grouped report: `Docs/researches/groups/group-007380-f6ec1af6feeb_research.md`

## `sources/mold/src/output-file-unix.cc`
- Purpose: Unix output-file backend for executable/shared-object/object emission, supporting mmap-based output and a locking variant.
- Important symbols/configuration: `OutputFile<E>::open`, `MemoryMappedOutputFile`, `LockingOutputFile`, helper `open_or_create_file`, `get_umask`. Uses temporary file rename strategy and optional `MADV_HUGEPAGE`.
- Dependencies: `OutputFile` abstraction from `mold.h`, POSIX file APIs, `std::filesystem`, Linux-specific `fstatfs`/`fallocate` optimization.
- Integration role: final sink for bytes produced by `copy_chunks`. It decides between heap-backed output (`MallocOutputFile`) for special files/stdout and mmap-backed temp-file output for regular files.
- Risks: rename-based replacement and `output_tmpfile` globals interact with signal cleanup paths elsewhere. The “reuse existing file by renaming to temp” optimization is platform/FS sensitive. `LockingOutputFile` writes dummy bytes early so stale debug files become unusable until rewritten.
- Study notes: this file shows the operational model for safe/fast output replacement on Unix: write temp file, map it, close/unmap, then atomically rename into place.
