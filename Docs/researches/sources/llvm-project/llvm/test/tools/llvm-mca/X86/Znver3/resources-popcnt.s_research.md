# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-popcnt.s

Source group: `group-007168-a3d950ab70ed`
Grouped report: `Docs/researches/groups/group-007168-a3d950ab70ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-popcnt.s`
Purpose: Znver3 regression test for `popcnt` across word/dword/qword register and memory forms. Like `lzcnt`, it shows register forms as `1` uOp with latency `1`, with 32/64-bit throughput better than 16-bit, and memory forms as load-marked `1` uOp operations with latency `5` and combined AGU/LSU/load plus ALU pressure. Integration role is to keep bit-manipulation instructions mapped to the right scheduler resources and operand-width classes. Study note: this file is nearly a sibling of `resources-lzcnt.s`; differences between them would likely signal deliberate model divergence.
