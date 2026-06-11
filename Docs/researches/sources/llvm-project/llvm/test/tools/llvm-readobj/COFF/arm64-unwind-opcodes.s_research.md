# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-unwind-opcodes.s

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-unwind-opcodes.s`
ARM64 non-packed unwind-opcode test with explicit `.xdata` bytes. It validates decoded prologue opcodes `add fp, sp, #16`, `mov fp, sp`, `str d8`, `str x19`, and an epilogue scope reversing them. Integration role is bytecode-level decoder coverage; risk is manual opcode encoding errors.
