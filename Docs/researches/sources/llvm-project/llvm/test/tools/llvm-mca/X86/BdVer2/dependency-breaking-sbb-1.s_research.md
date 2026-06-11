# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/dependency-breaking-sbb-1.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/dependency-breaking-sbb-1.s`
Purpose: proves `sbb reg, reg` is value-dependency-breaking but still serialized by implicit `EFLAGS`. Important symbols are the two `sbbl` ops and the 1.00 IPC / 2.0 block throughput checks under BdVer2. Integration role is flag-dependency regression coverage; risk is high sensitivity to implicit-flags modeling and scheduler timing.
