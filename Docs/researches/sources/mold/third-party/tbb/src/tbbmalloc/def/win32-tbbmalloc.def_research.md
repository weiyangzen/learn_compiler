# Research: sources/mold/third-party/tbb/src/tbbmalloc/def/win32-tbbmalloc.def

Source group: `group-007410-6bb26073f700`
Grouped report: `Docs/researches/groups/group-007410-6bb26073f700_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc/def/win32-tbbmalloc.def`
- Purpose: PE export definition file for 32-bit Windows builds.
- Exported API: C allocator entry points plus decorated MSVC C++ pool API names (`?pool_create@rml@@...` etc.).
- Integration role: fixes exported names for DLL consumers and bridges MSVC decoration differences relative to ELF/Mach-O builds.
- Risks: decorated names are compiler-ABI specific; any calling convention or parameter-width change breaks compatibility. This file exports no internal helpers, so fallback/safer behavior must remain reachable through the listed entry points only.
