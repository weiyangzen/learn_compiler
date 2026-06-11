# Research: sources/llvm-project/llvm/test/MC/X86/VMFUNC-32.s

Source group: `group-006958-e8662e596ce5`
Grouped report: `Docs/researches/groups/group-006958-e8662e596ce5_research.md`

## `sources/llvm-project/llvm/test/MC/X86/VMFUNC-32.s`
- Purpose: minimal 32-bit encoding test for Intel `vmfunc`.
- Important coverage: one instruction, one fixed encoding `0f 01 d4`.
- Dependencies: parser and fixed-opcode emission only.
- Integration role: acts as a canary for instruction-table presence.
- Risks/study notes: tiny scope; if operand rules or feature gating change, this file alone will not explain broader behavior.
