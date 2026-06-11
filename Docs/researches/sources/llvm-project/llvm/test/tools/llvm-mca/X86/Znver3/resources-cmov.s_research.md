# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-cmov.s

Source group: `group-007167-ecdd0182365b`
Grouped report: `Docs/researches/groups/group-007167-ecdd0182365b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-cmov.s`
- Purpose: broad regression matrix for conditional moves on Zen 3 across all condition codes and operand widths.
- Important configuration: same runner; coverage spans 16-bit, 32-bit, and 64-bit `cmovcc` forms, first register-register then memory-register, for all 16 condition-code variants (`o/no/b/ae/e/ne/be/a/s/ns/p/np/l/ge/le/g`).
- Important symbols/data: every register form is modeled as `1` uOp, latency `1`, throughput `0.50`; every memory form is `1` uOp, latency `5`, throughput `0.50`, with `MayLoad`.
- Dependencies/integration: ties the cmov scheduling data and mnemonic printer normalization to llvm-mca output. The resource table shows register forms split across `Zn3ALU0` and `Zn3ALU3`, while memory forms add AGU/LSU/load pressure.
- Risks: this is heavily repetitive and mostly checks uniformity, so a systemic printer or table change can create huge diffs; it does not test flag production, only consumption-side scheduling.
- Study notes: the interesting result is sameness: condition code and width do not change the modeled cost here; only the memory source changes latency/resource usage.
