# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/x86_64-unwind-preferred-symbol-gcc.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/x86_64-unwind-preferred-symbol-gcc.yaml`
Object-level x86_64 unwind test for GCC-like section-relative `.pdata` relocations. Important symbols are external `func1`/`func2`, section symbol `.text`, and shared `.xdata`; the expected output should prefer function names over section names for start/end addresses. It exercises symbol selection heuristics in the x64 unwind printer.
