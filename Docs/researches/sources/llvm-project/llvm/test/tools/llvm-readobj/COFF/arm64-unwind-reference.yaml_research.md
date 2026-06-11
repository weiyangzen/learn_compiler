# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-unwind-reference.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-unwind-reference.yaml`
YAML fixture validating several ways of referencing ARM64 exception records: section base plus offset, direct symbol, and symbol plus offset. Important symbols are `func`, `func2`, `func3`, `func4`, `func3_xdata`, and the four small unwind payloads in `.xdata`. It integrates low-level reference-resolution tests; risk is maintaining relocation math and displayed names/offsets together.
