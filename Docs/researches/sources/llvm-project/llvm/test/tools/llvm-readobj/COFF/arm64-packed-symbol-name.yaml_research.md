# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-packed-symbol-name.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-packed-symbol-name.yaml`
YAML fixture checking symbol-name resolution for packed ARM64 unwind info. The important configuration is a `.pdata` section whose record points at a function starting at `.text+0`, and `FileCheck` expects `Function: entry (0x140001000)`. Integration role is name selection rather than unwind semantics.
