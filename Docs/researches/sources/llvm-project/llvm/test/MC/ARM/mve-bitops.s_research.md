# Research: sources/llvm-project/llvm/test/MC/ARM/mve-bitops.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/mve-bitops.s`
Purpose: broad MVE bitwise/immediate/element-move coverage, including invalid-immediate negatives and predicated VPT forms. Important configuration compares `+mve` vs `+mve.fp,+fp64`; instruction families include `vorr/vorn/vbic/vand`, `vrev*`, `vmvn`, `veor`, `vmov` lane moves, and `vpst/vpste`-controlled aliases. Integration role is MVE integer datapath encoding and operand validation; risk is that some forms are legal without FP while others reuse FP-enabled syntax, so feature boundaries matter.
