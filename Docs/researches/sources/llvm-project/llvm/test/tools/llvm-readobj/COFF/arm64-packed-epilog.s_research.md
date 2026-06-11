# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-packed-epilog.s

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-packed-epilog.s`
ARM64 test for packed epilogue data plus an attached exception handler. Key fields are the `.xdata` header bytes, a single `end` opcode in the prologue, and explicit handler routine/parameter words `0x11223344` and `0x55667788`. It exercises `ExceptionData: Yes` decoding in packed form.
