# Research: sources/perfetto/include/perfetto/ext/base/scoped_mmap.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/scoped_mmap.h`
Purpose: RAII wrapper for memory-mapped file regions plus file ownership. Important symbols/config: `PERFETTO_HAS_MMAP()`, `ScopedMmap::FromHandle`, `reset`, `ReadMmapFilePart`, `ReadMmapWholeFile`, and platform-specific `InheritMmappedRange`. Dependencies/integration: combines mapping lifetime with `ScopedPlatformHandle`; Windows additionally tracks a mapping handle. Risks/study: validity is separate from file existence, and only the declared supported OSes expose mmap functionality.
