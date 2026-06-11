# Research: sources/llvm-project/llvm/test/MC/X86/msrlist-64-att.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/msrlist-64-att.s`
Purpose: simple encoding smoke test for zero-operand `rdmsrlist` and `wrmsrlist`, run through both AT&T and Intel pretty-printers. Important symbols are the fixed encodings `[0xf2,0x0f,0x01,0xc6]` and `[0xf3,0x0f,0x01,0xc6]`. Integration role: guards opcode-table registration; risk is mnemonic collision with related `wrmsrns`.
