# Research: sources/mold/src/entry.cc

Source group: `group-007379-729c9fa6e128`
Grouped report: `Docs/researches/groups/group-007379-729c9fa6e128_research.md`

## `sources/mold/src/entry.cc`

- Purpose: program entrypoint and version string definition.
- Important symbols/configuration:
  - `mold::mold_version` is compiled from `MOLD_VERSION` and optional `MOLD_GIT_HASH`, always advertising GNU ld compatibility.
  - `main()` conditionally configures mimalloc and then dispatches to `mold::mold_main<mold::MOLD_FIRST_TARGET>`.
- Dependencies: `config.h`, `mold.h`, `mold-git-hash.h`, and optional mimalloc headers under `MOLD_USE_MIMALLOC` / `MOLD_USE_SYSTEM_MIMALLOC`.
- Integration role: the one TU that intentionally includes `mimalloc-new-delete.h` when using system mimalloc, because global `new/delete` override must happen once.
- Risks: compile-time macro combinations change allocator behavior; mimalloc warning suppression is global; the “include only in one source file” comment is an important build constraint.
- Study notes: runtime logic here is minimal; most behavior is selected at compile time.
