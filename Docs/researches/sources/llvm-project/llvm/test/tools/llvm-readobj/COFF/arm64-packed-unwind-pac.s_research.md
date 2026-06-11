# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-packed-unwind-pac.s

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-packed-unwind-pac.s`
ARM64 packed-unwind test specifically for pointer authentication. The packed `.pdata` word encodes `CR=2`, and the expected decoded prologue includes `pacibsp`, `stp x29, lr`, and `mov x29, sp`. It integrates PAC-aware unwind decoding; risk is that PAC opcodes are architecture-specific and easy to regress in display logic.
