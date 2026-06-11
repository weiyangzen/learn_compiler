# Research: sources/mold/src/output-file-win32.cc

Source group: `group-007380-f6ec1af6feeb`
Grouped report: `Docs/researches/groups/group-007380-f6ec1af6feeb_research.md`

## `sources/mold/src/output-file-win32.cc`
- Purpose: Windows output-file backend parallel to the Unix one.
- Important symbols/configuration: `MemoryMappedOutputFile`, `OutputFile<E>::open`, stubbed `LockingOutputFile` that immediately fatals as unsupported.
- Dependencies: Windows file/mapping APIs (`CreateFileA`, `CreateFileMapping`, `MapViewOfFile`, `WriteFile`, `SetFilePointer`) plus shared `OutputFile`/`MallocOutputFile` definitions from `mold.h`.
- Integration role: provides the final write path on Windows, choosing heap-backed output for special files and mapping-backed output for regular disk files.
- Risks: comment explicitly notes missing temp-file strategy; unlike Unix, this backend overwrites directly with `CREATE_ALWAYS`. `LockingOutputFile` is unsupported, so any caller relying on that path must be gated elsewhere.
- Study notes: compare against the Unix backend to spot platform gaps: no atomic rename temp flow, no file-locking implementation, and simpler special-file detection.
