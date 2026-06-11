# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmla-diagnostics.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmla-diagnostics.s`
Comprehensive negative test for SME2p1 `fmla` across three operand families: single-vector, indexed-vector, and vector-list-by-vector-list forms. It covers list shape, restricted source vector range `z0.h..z15.h` for certain forms, `w8..w11` selector registers, selector immediates `[0,7]`, matrix suffix rules, and lane bounds `[0,7]`. Integration role is strong operand-parser regression coverage; study note: this is one of the clearest files for understanding how SME2p1 overloads one mnemonic across multiple operand classes.
