# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512vp2intersectvl.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512vp2intersectvl.s`
Purpose: AVX-512VL companion test for `vp2intersectd/q` on XMM and YMM widths with width-appropriate broadcast forms. Important details are the width-sensitive memory latencies: XMM memory forms are 7 cycles, YMM memory forms 8 cycles, while register forms remain `1 uOp / 1 cyc / 0.50 RT`. Dependencies and integration match the full-width test, but this file specifically guards VL encoding coverage and printing of `%k0` outputs. Study note: the port model is identical across widths, so the only visible width effect in this file is memory latency.
