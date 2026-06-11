# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-lzcnt.s

Source group: `group-007114-c26b1298abf6`
Grouped report: `Docs/researches/groups/group-007114-c26b1298abf6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-lzcnt.s`
Purpose: verifies `lzcnt` for 16/32/64-bit register and memory-source forms. Important symbols are the width-specific mnemonics and the checks locking register forms to `1` uOp, latency `3`, throughput `1.00`, with memory forms adding a load uOp and latency `8`. Dependencies are `llvm-mca`, FileCheck, and Haswell’s integer-bitmanip scheduling data. Risks: only direct register and simple memory operands are covered; no contention scenarios are modeled. Study notes: all widths behave identically in the scheduler, and load forms consume ports 2/3 plus port 1 compute.
