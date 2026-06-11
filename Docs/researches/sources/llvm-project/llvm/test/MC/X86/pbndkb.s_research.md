# Research: sources/llvm-project/llvm/test/MC/X86/pbndkb.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/pbndkb.s`
Purpose: single-instruction smoke test for `pbndkb` in both syntax variants. Important config is the fixed encoding `[0x0f,0x01,0xc7]`. Integration role: ensures the instruction is registered and printer-stable; risk is accidental mnemonic removal or aliasing.
