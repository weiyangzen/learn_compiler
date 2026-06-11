# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-win-error1.s

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-win-error1.s`
Negative ARM64 unwind test with intentionally bad opcodes `0xef` and `0xff` embedded in `.xdata`. The expected behavior is graceful display of “Bad opcode!” entries rather than a hard failure. It exercises decoder error reporting on malformed-but-readable streams.
