# Research: sources/mold/third-party/mimalloc/include/mimalloc-override.h

Source group: `group-007390-aac3d3d42d65`
Grouped report: `Docs/researches/groups/group-007390-aac3d3d42d65_research.md`

## `sources/mold/third-party/mimalloc/include/mimalloc-override.h`
Macro-based header that rewrites standard C/POSIX/Microsoft allocation APIs like `malloc`, `realloc`, `free`, `strdup`, aligned allocators, and related helpers to `mi_*` equivalents. Its role is source-level redirection when a project can consistently include it everywhere. Dependency is just `mimalloc.h`, but integration risk is high: macro replacement can silently affect third-party code, headers, overload resolution, and allocator ownership across module boundaries.
