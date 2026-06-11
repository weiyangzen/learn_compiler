# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/clear-super-register-2.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/clear-super-register-2.s`
Long-latency `vdivps %ymm0, %ymm1, %ymm3` is followed by `vaddps %xmm0, %xmm1, %xmm3` and many YMM adds. The visible intent is that the XMM write clears the upper half of `YMM3`, killing the divide result so later YMM consumers do not wait for the 38-cycle divide; throughput stays divide-limited, making this a precise rename/partial-register regression for vector regs.
