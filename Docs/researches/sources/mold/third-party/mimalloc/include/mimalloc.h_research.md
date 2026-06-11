# Research: sources/mold/third-party/mimalloc/include/mimalloc.h

Source group: `group-007390-aac3d3d42d65`
Grouped report: `Docs/researches/groups/group-007390-aac3d3d42d65_research.md`

## `sources/mold/third-party/mimalloc/include/mimalloc.h`
Primary public C/C++ API header for mimalloc. It defines export/attribute macros, standard allocation APIs, extended allocation/alignment/reallocation routines, heap-local allocation APIs, stats/options/process hooks, arena/subprocess/guarded-object experimental APIs, convenience typed macros, and C++ STL allocators (`mi_stl_allocator`, heap-specific allocators). Integration role is the central ABI contract for all library users; it depends on standard headers and conditionally injects extensive C++ templates. Risks are breadth and feature tiering: many “experimental” APIs live beside stable ones, compile-time macros affect calling/visibility semantics, and consumers must be careful with heap ownership/thread affinity when using `mi_heap_t`.
