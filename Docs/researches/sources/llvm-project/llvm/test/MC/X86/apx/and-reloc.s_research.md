# Research: sources/llvm-project/llvm/test/MC/X86/apx/and-reloc.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/and-reloc.s`
- Purpose: relocation-width test for APX `and` symbolic immediates, analogous to `add-reloc.s`.
- Important details: checks `{evex}`, `{nf}`, 2-operand and 3-operand forms, register and memory destinations, and expected ELF relocations `R_X86_64_8/16/32/32S`.
- Integration/risk/study notes: confirms relocation selection is driven by encoded immediate width for `and`, including APX three-operand spellings; `andq` again deliberately maps to signed 32-bit relocation.
