# Research: sources/llvm-project/llvm/test/MC/X86/PPRO-32.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/PPRO-32.s`
- Purpose: regression test for Pentium Pro-era instructions in 32-bit mode: integer `cmov*`, x87 `fcmov*`/`fcomi*`, `sysenter`, `sysexitl`, and `ud2`.
- Important coverage: one representative register form for each conditional move opcode and several x87 stack-register opcodes, plus system instructions with fixed encodings.
- Integration role and study notes: this is effectively a compact opcode table sanity test for old instruction families. Risk is shallow operand coverage: only reg-reg `cmov` is checked, not memory-source forms.
