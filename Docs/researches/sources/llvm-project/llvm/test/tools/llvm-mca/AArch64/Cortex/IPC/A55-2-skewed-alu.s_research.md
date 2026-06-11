# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/IPC/A55-2-skewed-alu.s

Source group: `group-007029-4d65105c6b70`
Grouped report: `Docs/researches/groups/group-007029-4d65105c6b70_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/IPC/A55-2-skewed-alu.s`
- Purpose: documents a known A55 hardware behavior that LLVM MCA does not model yet.
- Important symbols/configuration: marked `XFAIL: *`; checks only require `IPC: 2.00`. Comments describe the “secondary skewed ALU in the Ex1 stage” and earlier result availability for simple ALU ops.
- Dependencies: `llvm-mca`/`FileCheck`, but deliberately expected to fail.
- Integration role: executable documentation of a scheduling-model gap for dependent simple ALU dual-issue.
- Risks: because it is globally XFAIL, it can mask unrelated regressions in this file until the model support is implemented.
- Study notes: the sequence `add w8,...; add w10,w8,...; add w12,w8,...` is designed to show dependency-breaking by hardware skewing, not by normal independence.
