# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-movbe.s

Source group: `group-007168-a3d950ab70ed`
Grouped report: `Docs/researches/groups/group-007168-a3d950ab70ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-movbe.s`
Purpose: validate `movbe` load/store modeling for 16/32/64-bit operands on Znver3. The file’s important symbols are the six `movbe` forms and the checks showing stores as `2` uOps with store pressure, while loads are `1` uOp with load pressure and width-dependent latency/throughput (`movbew` load latency `4`, wider loads `5`, 32/64-bit load throughput `0.33`). Integration role is confirming that endian-swapping memory ops are not treated like plain `mov`; visible resource pressure shows both ALU and memory-system involvement. Risk/study note: because the file only covers one addressing mode, it validates scheduler cost more than decoder/address-generation corner cases.
