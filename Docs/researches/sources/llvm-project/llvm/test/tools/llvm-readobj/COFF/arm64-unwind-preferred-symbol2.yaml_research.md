# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-unwind-preferred-symbol2.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-unwind-preferred-symbol2.yaml`
Second preferred-symbol test where `.pdata` relocations point to `.text` plus immediate offsets, and readobj should still print `func1`/`func2`. Important elements are two functions in one `.text`, one shared `.xdata`, and `.pdata` records using section relocations plus offsets. Study note: this distinguishes symbol lookup from raw relocation target naming.
