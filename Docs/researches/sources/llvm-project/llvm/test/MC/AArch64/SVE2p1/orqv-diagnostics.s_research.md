# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/orqv-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/orqv-diagnostics.s`
Purpose: negative test for `orqv` horizontal OR-reduction instructions. Symbols/config: checks restricted predicate range `p0..p7`, invalid destination register class rejection, and element-width mismatch errors. Deps/integration: validates parser/type-checking for new SVE2.1 reduction forms. Risks/study: useful to distinguish “wrong register class” diagnostics from “wrong element width” diagnostics.
