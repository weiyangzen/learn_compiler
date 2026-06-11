# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmul-diagnostics.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmul-diagnostics.s`
Negative tests for `bfmul` under `+sme2,+sve-bfscale`. The key constraints are grouped-list cardinality/alignment for 2-register and 4-register forms, matching element types, restricted single-vector register range (`z0.h..z15.h`), and correct destination/source operand class combinations for list-vs-list and list-vs-single variants. Integration role is parser validation for a non-ZA grouped-vector arithmetic instruction. Risk is combinatorial complexity: many near-duplicate invalid cases exist because the instruction supports several operand arities.
