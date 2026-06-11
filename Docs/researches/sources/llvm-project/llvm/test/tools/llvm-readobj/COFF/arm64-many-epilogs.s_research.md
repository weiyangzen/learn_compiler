# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-many-epilogs.s

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-many-epilogs.s`
Regression test for ARM64 unwind metadata with `EpilogueScopes: 256`. The file intentionally uses truncated `.xdata` so `llvm-readobj` should fail, but only after reporting the large epilogue-scope count. Integration role is guarding against old `uint8_t` truncation bugs; risk is low beyond the crafted malformed input.
