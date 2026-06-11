# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/reg-move-elimination-mmx.s

Source group: `group-007165-ae88be2d940b`
Grouped report: `Docs/researches/groups/group-007165-ae88be2d940b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/reg-move-elimination-mmx.s`
- Purpose: checks that MMX register-to-register `movq` on Znver3 is not rename-eliminated like XMM/GPR move chains.
- Important configuration: single-region test, `-iterations=100`, `-timeline`, `-register-file-stats`; eight instructions rotate values through `%mm0`..`%mm7`.
- Key expectations: each `movq %mmN, %mmM` is `1` uOp, latency `1`, throughput `0.25`; register-file stats show `800` mappings created and `66` max live mappings in `Zn3FpPRF`, with no move-elimination counters.
- Integration role: anchors legacy MMX behavior to FP physical-register allocation and FP pipe usage, with resource pressure spread across `Zn3FP0`..`Zn3FP3`.
- Risks/study notes: long scheduler waits (`31`-`37` cycles average) show dependency buildup; this file distinguishes MMX from modern SIMD rename elimination and would fail if MMX were ever remapped onto a different rename/elimination path.
