# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/dependency-breaking-sbb-2.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/dependency-breaking-sbb-2.s`
Purpose: mixed case where `sbb %eax,%eax` does not need `EAX` from `imul`, but still waits on `EFLAGS` from `add`. The test checks that `imul` can overlap while `sbb` remains chained to `add`, with distinct `PdMul` and EX-pipe pressure. Integration is a targeted dependency-graph regression; study note: this separates register-value independence from flag dependence.
