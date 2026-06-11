# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/mulx-lo-reg-use.s

Source group: `group-007163-018431068e97`
Grouped report: `Docs/researches/groups/group-007163-018431068e97_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/mulx-lo-reg-use.s`
- Purpose: checks loop-carried behavior when the explicit source register is also the low destination of `mulx*`.
- Important symbols/configuration: two single-instruction regions, `mulxl %eax, %eax, %ecx` and `mulxq %rax, %rax, %rcx`, with `-iterations=2`.
- Dependencies: Znver3 `llvm-mca` BMI2 scheduling data and same-register operand alias handling.
- Integration role: ensures the recurrence for low-result self-use is modeled as a 4-cycle instruction with 1.0 throughput and no unexpected extra stall from register aliasing.
- Risks: alias-resolution bugs in `mulx` operand semantics could accidentally treat this like the high-result case or the same-destination case.
- Study notes: total cycles are 10 for two iterations, slightly better than the “same destination registers” test, which helps distinguish low-result reuse from high-result reuse.
