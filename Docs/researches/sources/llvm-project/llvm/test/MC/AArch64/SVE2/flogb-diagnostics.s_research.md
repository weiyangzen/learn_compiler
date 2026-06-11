# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/flogb-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/flogb-diagnostics.s`
Purpose: negative tests for predicated floating `flogb`, rejecting `.b`, rejecting `/z` unless a newer ISA exists, and constraining restricted predicates. Integration role is validation of lane width and predicate mode for predicated unary FP ops. Risk is that if `flogb` feature gating evolves, the `/z` diagnostic could change. Study note: this file shows `flogb` is only meaningful for `.h/.s/.d`.
