# Research: sources/perfetto/include/perfetto/ext/base/scoped_file.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/scoped_file.h`
Purpose: generic RAII resource wrapper plus common file/handle aliases. Important symbols: `ScopedResource<T,...>`, `ScopedFile`, `ScopedFstream`, `ScopedPlatformHandle`, and on non-Windows `ScopedDir`; validity checking is customizable. Dependencies/integration: underpins much of the base layer’s OS resource management. Risks/study: `CheckClose` can turn close failures into `PERFETTO_CHECK`, and pointer invalid-value mismatches are explicitly warned against.
