# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-f16c.s

Source group: `group-007114-c26b1298abf6`
Grouped report: `Docs/researches/groups/group-007114-c26b1298abf6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-f16c.s`
Purpose: checks Haswell modeling for F16C half/float conversion instructions `vcvtph2ps` and `vcvtps2ph` in XMM/YMM and reg/mem/store variants. Important symbols are the immediate rounding mode `$0`, width distinctions, and checks that separate load-backed vs store-backed forms via `MayLoad`/`MayStore`. Dependencies: `llvm-mca`, `FileCheck`, AVX/F16C instruction definitions, and Haswell port mappings. Risks: only one immediate rounding value is sampled, and the test validates throughput/latency tables rather than conversion correctness. Study notes: register conversions are two-uOp operations on FP ports, memory loads add ports 2/3, and store forms add port 4 plus store-address pressure; YMM `vcvtps2ph` has higher latency than XMM.
