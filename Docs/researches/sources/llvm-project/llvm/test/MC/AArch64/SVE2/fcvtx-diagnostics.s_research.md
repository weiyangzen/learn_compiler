# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fcvtx-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fcvtx-diagnostics.s`
Purpose: negative validation for `fcvtx`, enforcing only `.d -> .s` forms, banning `/z` except in newer ISA revisions, and restricting predicates. It does not include MOVPRFX negatives, focusing instead on width and predicate legality. Integration role is ensuring the assembler distinguishes `fcvtx` from related convert instructions and feature levels; risk is exact wording dependence on the `sve2p2/sme2p2` hint. Study note: all invalid-width cases use the same mnemonic, making this a compact specification of accepted operand shape.
