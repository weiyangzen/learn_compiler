# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-popcnt.s

Source group: `group-007114-c26b1298abf6`
Grouped report: `Docs/researches/groups/group-007114-c26b1298abf6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-popcnt.s`
Purpose: checks `popcnt` on 16/32/64-bit register and memory operands. Important symbols are the width variants and the uniform `CHECK` expectations: register forms are `1` uOp, latency `3`, throughput `1.00`; memory forms are `2` uOps, latency `8`, with `MayLoad`. Dependencies are `llvm-mca`, FileCheck, and Haswell integer-popcount scheduling entries. Risks: narrow coverage, but enough to detect table drift; semantics and flag behavior are not validated. Study notes: model is identical to `lzcnt` in shape, with port 1 compute plus load ports for memory inputs.
