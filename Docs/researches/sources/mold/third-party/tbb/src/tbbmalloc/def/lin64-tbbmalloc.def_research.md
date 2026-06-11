# Research: sources/mold/third-party/tbb/src/tbbmalloc/def/lin64-tbbmalloc.def

Source group: `group-007410-6bb26073f700`
Grouped report: `Docs/researches/groups/group-007410-6bb26073f700_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc/def/lin64-tbbmalloc.def`
- Purpose: Linux 64-bit export map for `tbbmalloc`.
- Exported API: same allocator/public pool surface as the 32-bit map, but with 64-bit Itanium C++ mangled names (`size_t`/`intptr_t` width changes are reflected in the symbol spellings).
- Hidden/local symbols: masks internal TBB/RML/ITT and Intel runtime symbols from the dynamic symbol table.
- Integration role: this is the ABI contract for 64-bit Linux shared builds; the allocator’s public C and C++ entry points must stay aligned with these names.
- Risks: pool function name differences versus `lin32` are intentional ABI differences, not duplicates. Any signature drift in public pool APIs will silently desynchronize the def file from object code until link/package time.
