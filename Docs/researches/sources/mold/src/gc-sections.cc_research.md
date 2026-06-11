# Research: sources/mold/src/gc-sections.cc

Source group: `group-007379-729c9fa6e128`
Grouped report: `Docs/researches/groups/group-007379-729c9fa6e128_research.md`

## `sources/mold/src/gc-sections.cc`

- Purpose: implements `--gc-sections` as a parallel mark-sweep over the relocation graph.
- Important symbols/configuration:
  - `should_keep()` roots retained sections (`SHF_GNU_RETAIN`, notes, init/fini arrays, ctor/dtor/init/fini naming rules, PPC32 `.got2`).
  - `build_start_stop_map()` indexes allocatable C-identifier section names for synthesized `__start_` / `__stop_` handling.
  - `collect_root_set()` seeds roots from non-GC sections, `gc_root` / exported symbols, and `.eh_frame` CIE references.
  - `visit_section()` traverses FDE references, normal relocations, section fragments, `__start_/__stop_` aliases, and ARM `.exidx`.
  - `sweep()` kills unvisited sections and optionally prints them.
- Dependencies: `mold.h`, TBB concurrent containers/parallel loops, `InputSection`, `Symbol`, `SectionFragment`, `CieRecord`, `FdeRecord`.
- Integration role: liveness pruning before layout/output; works in terms of already parsed sections and relocations.
- Risks:
  - traversal correctness depends on relocation/symbol attachment being fully normalized first;
  - `saved_bytes` is never incremented in the reporting path in this snippet, so the summary is currently misleading;
  - `__start_/__stop_` logic only applies to section names that are valid C identifiers.
- Study notes: non-`SHF_ALLOC` sections are marked visited immediately rather than participating in GC.
