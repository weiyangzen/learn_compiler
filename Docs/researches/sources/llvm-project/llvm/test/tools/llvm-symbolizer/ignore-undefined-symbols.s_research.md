# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/ignore-undefined-symbols.s

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/ignore-undefined-symbols.s`
Purpose: ensures symbolization does not surface undefined callees while walking an object’s symbols/debug info. Important symbols are defined global `foo` and undefined `bar`; the test expects only `foo` with the assembly source line. Dependencies are `llvm-mc -g` and symbol-table filtering in `llvm-symbolizer`. Integration role is protecting against false positives from undefined symbol entries; risk is low and centered on symbol iteration policy.
