# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/bottleneck-hints-2.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/bottleneck-hints-2.s`
Single-instruction bottleneck test for `vhaddps %xmm0, %xmm0, %xmm1` under `-iterations=100 -bottleneck-analysis`. The checks pin this to a pure resource-pressure case on `JFPA` and `JFPU0` with no data dependencies, so it guards BtVer2 FP pipe attribution more than generic timeline behavior.
