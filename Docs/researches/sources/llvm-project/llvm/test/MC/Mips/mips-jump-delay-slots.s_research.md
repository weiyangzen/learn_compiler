# Research: sources/llvm-project/llvm/test/MC/Mips/mips-jump-delay-slots.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-jump-delay-slots.s`
- Purpose/coverage: reorder-mode behavioral test that every branch/jump form automatically gets a delay-slot `nop`; covers classic branches, branch-likely forms, FP branches with and without explicit `fcc`, and jump aliases.
- Integration/risk/study notes: important for assembler scheduling semantics rather than raw encodings; alias lowering is part of the contract (`j $7 -> jr`, `jal $25 -> jalr`), so failures point at instruction-expansion or implicit-nop insertion logic.
