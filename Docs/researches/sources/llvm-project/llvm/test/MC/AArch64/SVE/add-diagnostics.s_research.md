# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/add-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/add-diagnostics.s`
Broad negative coverage for SVE `add`: invalid registers/kinds, width mismatches, bad predicate suffixes, restricted predicate range, tied-destination requirements for predicated forms, immediate-range/shift rules, and movprfx unpredictability. Study note: the immediate diagnostics clearly define the accepted encoding space for scalar immediates by element width.
