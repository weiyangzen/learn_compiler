# Research: sources/mold/third-party/tbb/src/tbbmalloc/def/win64-tbbmalloc.def

Source group: `group-007410-6bb26073f700`
Grouped report: `Docs/researches/groups/group-007410-6bb26073f700_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc/def/win64-tbbmalloc.def`
- Purpose: PE export definition file for 64-bit Windows builds.
- Exported API: same public allocator surface as `win32`, with 64-bit MSVC-mangled pool symbols (`_J`, `_K`, pointer-width differences).
- Integration role: authoritative DLL export list for x64 Windows consumers.
- Risks: symbol spellings differ materially from `win32`; mixing them would fail linkage. Public ABI stability for pool functions depends on keeping these decorated names synchronized with source signatures.
