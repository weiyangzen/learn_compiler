# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-bmi1.s

Source group: `group-007145-8547c50f7438`
Grouped report: `Docs/researches/groups/group-007145-8547c50f7438_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-bmi1.s`
This file isolates BMI1 Skylake modeling for `andn`, `bextr`, `blsi`, `blsmsk`, `blsr`, and `tzcnt` across register and memory forms. Important symbols are just the instruction variants and their checked aliases (`andnl`, `bextrl`, etc.), with the same `llvm-mca`/`FileCheck` dependency pattern as other tests. Integration-wise it verifies that simple bit-manipulation ops stay cheap while `bextr` takes 2 uOps and `tzcnt` has longer latency and fixed port-1 use. Study note: memory operands systematically add one load uOp and port 2/3 pressure; risk is that alias spelling or operand-size normalization changes can break checks even if scheduling intent is unchanged.
