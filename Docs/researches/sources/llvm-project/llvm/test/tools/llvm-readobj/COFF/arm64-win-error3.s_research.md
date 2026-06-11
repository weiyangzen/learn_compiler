# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-win-error3.s

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-win-error3.s`
Negative test for opcode overrun within allocated unwind data. The crafted trailing opcode `0xe0` requires more bytes than remain, and the expected output explicitly reports that the opcode goes past the unwind data. It targets precise bounds-check diagnostics in the decoder.
