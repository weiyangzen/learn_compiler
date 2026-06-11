# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-lzcnt.s

Source group: `group-007168-a3d950ab70ed`
Grouped report: `Docs/researches/groups/group-007168-a3d950ab70ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-lzcnt.s`
Purpose: verify Znver3 modeling for `lzcnt` in word/dword/qword register and memory-source forms. Important symbols are just the six mnemonics plus the shared resource table; dependencies are `llvm-mca`, `FileCheck`, and the backend instruction scheduling model that decides the shown load/ALU split. Register forms are cheap (`1` uOp, latency `1`), with 32/64-bit throughput better than 16-bit (`0.25` vs `1.00`); memory forms stay `1` uOp but pick up load marking, latency `5`, AGU/LSU/load pressure, and `0.33` throughput. Study note: this is a focused “same instruction across operand widths/addressing modes” test, so any change in load-folding or operand-width specialization will surface immediately.
