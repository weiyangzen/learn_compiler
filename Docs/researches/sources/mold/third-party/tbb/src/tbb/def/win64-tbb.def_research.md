# Research: sources/mold/third-party/tbb/src/tbb/def/win64-tbb.def

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/def/win64-tbb.def`
- Purpose: Windows 64-bit `.def` export table for TBB.
- Important contents: same major API surface as `win32-tbb.def`, but with 64-bit decorated names (`_K`, `_J`, `PEAX`, etc.).
- ABI detail: 64-bit exports cover allocator sizes, pipeline token counts, bounded queue parameters, scheduler handle finalization, and address waiting with widened integer types.
- Integration role: stabilizes the 64-bit DLL ABI and import library surface.
- Risks: as with the 32-bit file, decorated-name drift is easy to introduce and hard to diagnose at runtime.
