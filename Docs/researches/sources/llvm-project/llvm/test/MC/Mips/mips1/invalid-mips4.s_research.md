# Research: sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips4.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips4.s`
- Purpose/coverage: comprehensive MIPS4-on-MIPS1 negative suite covering non-zero `fcc` use, 64-bit ops, indexed FP memory, conditional moves, `eret`, and many FP convert/round variants.
- Integration/risk/study notes: this file is especially valuable for feature-cross-product coverage because MIPS4 mixes new FP condition-code namespace with new integer/CP instructions; failures can indicate either ISA gating or register-class rule bugs.
