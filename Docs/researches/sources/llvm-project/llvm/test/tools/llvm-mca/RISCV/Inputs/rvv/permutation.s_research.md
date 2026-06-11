# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/permutation.s

Source group: `group-007074-3ad115aa8796`
Grouped report: `Docs/researches/groups/group-007074-3ad115aa8796_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/permutation.s`
- Purpose: broad RVV permutation/move/merge/shuffle corpus, including scalar/vector moves, gathers, slides, compress, and mask-driven merges.
- Important symbols/config: visible families include `vmv.*`, `vmv{1,2,4,8}r.v`, `viota.m`, `vcompress.vm`, `vslide*`, `vrgather*`, `vrgatherei16.vv`, integer `vmerge.*m`, FP `vfmerge.vfm`, and FP slide variants.
- Dependencies/integration: depends on mask register `v0`, integer scalars (`x8`, `x30`), FP scalar `ft0`, and multiple vector source groups (`v16`, `v24`); it likely exercises many cross-lane and special-move execution paths for `llvm-mca`.
- Risks/study notes: this file mixes pure moves, lane rearrangements, and mask-controlled selects, so it is easy to misclassify during study; immediate-based slide/gather coverage again uses only `12`; register-group move ops (`vmvNr.v`) are especially relevant for ABI/tooling work because they model whole-register transfers.
