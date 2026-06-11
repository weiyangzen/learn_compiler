# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/reg-move-elimination-1.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/reg-move-elimination-1.s`
`vxorps` zeroes `%xmm0`, `vmovaps` copies it to `%xmm1`, then `vaddps` consumes it. Register-file stats require all moves to be optimizable and eliminated in `JFpuPRF`, with no execution-resource usage for the zero idiom or move; this is a rename-stage regression first, timeline test second.
