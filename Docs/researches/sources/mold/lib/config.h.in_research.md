# Research: sources/mold/lib/config.h.in

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/lib/config.h.in`
- Purpose: template for generated compile-time configuration header.
- Important symbols/config: version/libdir macros, first target, booleans for host features (`HAVE_MADVISE`, `HAVE_UNAME`), allocator config, and per-target support macros.
- Dependencies/integration: filled by CMake `configure_file` and included via generated `config.h`.
- Risks/study notes: target availability is build-generated, so code can compile conditionally across different configured target subsets.
