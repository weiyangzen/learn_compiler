# Research: sources/llvm-project/llvm/test/MC/X86/VMFUNC-64.s

Source group: `group-006958-e8662e596ce5`
Grouped report: `Docs/researches/groups/group-006958-e8662e596ce5_research.md`

## `sources/llvm-project/llvm/test/MC/X86/VMFUNC-64.s`
- Purpose: minimal 64-bit counterpart for `vmfunc`.
- Important coverage: same fixed encoding as 32-bit mode.
- Dependencies: parser and fixed-opcode tables.
- Integration role: confirms mode-independent availability in the assembler frontend.
- Risks/study notes: essentially a smoke test, not a broad regression harness.
