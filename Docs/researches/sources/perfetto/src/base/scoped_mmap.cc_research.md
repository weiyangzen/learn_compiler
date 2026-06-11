# Research: sources/perfetto/src/base/scoped_mmap.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/scoped_mmap.cc`
- Purpose: RAII wrapper for read-only file mappings and inherited mmap ranges.
- Important symbols: `ScopedMmap::{FromHandle, reset, InheritMmappedRange}`, free functions `ReadMmapFilePart`, `ReadMmapWholeFile`, helper `OpenFileForMmap`.
- Dependencies: platform mmap APIs, `file_utils`, `ScopedPlatformHandle`, file-size helper.
- Integration role: convenience layer for mapping files without exposing OS-specific cleanup details.
- Risks: only read-only mapping paths are visible; `ReadMmapWholeFile` rejects sizes that do not fit in `size_t`; unsupported platforms return invalid mappings without opening files.
- Study notes: Windows path avoids `base::OpenFile` because that helper would take an exclusive lock.
