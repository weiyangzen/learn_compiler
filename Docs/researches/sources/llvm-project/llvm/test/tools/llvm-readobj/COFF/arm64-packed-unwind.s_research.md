# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-packed-unwind.s

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-packed-unwind.s`
Broad ARM64 packed-unwind interpretation suite with `func1`-`func18`. Important configuration is the matrix of packed `.pdata` words exercising combinations of floating-point saves, integer saves, homed parameters, chained frame records, large/small frame sizes, and different `CR` modes. It is a high-value decoder conformance file; risk is the density of encoded constants and their tight coupling to exact textual rendering.
