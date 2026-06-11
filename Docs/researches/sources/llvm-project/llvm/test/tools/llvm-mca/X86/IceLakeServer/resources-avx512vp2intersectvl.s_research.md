# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512vp2intersectvl.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512vp2intersectvl.s`
Purpose: VL companion for `vp2intersectd/q`, covering XMM/YMM widths. Important coverage: XMM reg forms are 1 uOp, 1-cycle latency, 0.50 throughput; YMM reg forms keep 1-cycle latency/0.50 throughput, with memory forms at 7 cycles for XMM and 8 for YMM. Dependencies/integration: validates Tiger Lake VL scheduling and broadcast parsing (`1to4`, `1to8`, `1to2`, `1to4`). Risks/study notes: this file is mostly about width-sensitive latencies and throughput; any change to how `llvm-mca` prints broadcast or resource tables will create wide diff churn because every form is enumerated.
