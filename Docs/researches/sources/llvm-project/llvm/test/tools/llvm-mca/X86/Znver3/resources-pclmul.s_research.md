# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-pclmul.s

Source group: `group-007168-a3d950ab70ed`
Grouped report: `Docs/researches/groups/group-007168-a3d950ab70ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-pclmul.s`
Purpose: verify Znver3 scheduling for carry-less multiply `pclmulqdq` with register and memory operands. Important study points are the heavy FP-domain usage, `4` uOps even for the register form, latency `4`/throughput `2.00` for register input, and added load/LSU pressure with memory input raising latency to `11`. Integration role is validating specialized crypto/multiply execution resources rather than ordinary SIMD ALUs. Risk: only one immediate selector (`$11`) is exercised, so the test is strong on scheduler class selection but not on immediate-encoding diversity.
