# Research: sources/llvm-project/llvm/test/MC/Mips/mips-jump-instructions.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-jump-instructions.s`
- Purpose/coverage: positive encoding test for branch and jump syntax under both `mips32r2` and `mips64r2`, with `.set noreorder` so delay-slot `nop`s are explicit input rather than assembler-inserted output.
- Integration/risk/study notes: checks alias normalization (`j $7`, `jal $25`, `jal $4,$25`) and relocation-based `jalx lab` via `fixup_Mips_26`; this file complements `mips-jump-delay-slots.s` by separating encoding correctness from delay-slot insertion policy.
