# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/zero-idioms.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/zero-idioms.s`
Purpose: tests Znver4 zero-idiom and dependency-breaking behavior across GPR, MMX, XMM/YMM/ZMM, plus timeline and register-file stats. Important checks: scalar `sub/xor` self-ops get zero latency, many VEX/EVEX self-comparisons/subtractions/logic ops also collapse to latency `0` and no resource pressure, while some legacy MMX/SSE forms still consume FP resources with latency `1`; register-file stats show only 9 FP mappings and 0 integer mappings. Risks/study notes: very model-specific and sensitive to zero-idiom recognition, dependency-breaking, and PRF accounting changes.
