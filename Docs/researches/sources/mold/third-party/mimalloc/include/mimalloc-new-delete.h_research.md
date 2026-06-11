# Research: sources/mold/third-party/mimalloc/include/mimalloc-new-delete.h

Source group: `group-007390-aac3d3d42d65`
Grouped report: `Docs/researches/groups/group-007390-aac3d3d42d65_research.md`

## `sources/mold/third-party/mimalloc/include/mimalloc-new-delete.h`
C++ convenience header that globally overrides `operator new/delete` to route through mimalloc APIs. Important symbols are the `mi_decl_new*` attribute macros and the overload set covering plain, nothrow, sized-delete, and aligned new/delete when supported by the language/compiler. It depends on `<new>` and `mimalloc.h`, and integrates as an opt-in ABI-affecting bridge for C++ allocation semantics. Risks are ODR/linkage hazards if included in more than one translation unit, allocator-mixing bugs across binary boundaries, and global operator replacement side effects.
