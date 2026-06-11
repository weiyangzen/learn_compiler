# Research: sources/llvm-project/llvm/test/MC/X86/wrmsrns.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/wrmsrns.s`
Purpose: zero-operand `wrmsrns` smoke test across 32/64-bit modes and both syntax variants. Important config: fixed encoding `[0x0f,0x01,0xc6]`. Integration role: keeps the bare mnemonic distinct from the immediate-form tests; risk is aliasing with `wrmsrlist`.
