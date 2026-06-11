# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm-unwind-opcodes.s

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm-unwind-opcodes.s`
Thumb/ARM assembly test verifying `llvm-readobj --unwind` decodes verbose `.xdata` bytecode sequences into human-readable prologue/epilogue opcodes. Important symbols are `func0`-`func5`, `.pdata` runtime-function entries, and manually written `.xdata` records matched by extensive `FileCheck` expectations. Integration is direct unwind-opcode coverage; risk is synchronization between actual instruction streams, raw unwind bytes, and checked decoded text.
