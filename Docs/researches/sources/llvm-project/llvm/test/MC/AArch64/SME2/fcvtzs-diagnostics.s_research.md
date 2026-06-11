# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fcvtzs-diagnostics.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fcvtzs-diagnostics.s`
Negative tests for grouped `fcvtzs` under `+sme2`. The visible constraints are aligned 2-register grouped `.s` lists on both source and destination, with element-type compatibility enforced. Integration role is parser validation for signed-conversion on grouped vectors rather than single-vector or ZA forms. Risk is mainly that grouped destination/source errors can mask each other, so ordering of validation is part of the contract.
