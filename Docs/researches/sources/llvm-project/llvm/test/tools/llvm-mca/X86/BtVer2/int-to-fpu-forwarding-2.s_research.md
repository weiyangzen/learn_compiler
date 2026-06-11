# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/int-to-fpu-forwarding-2.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/int-to-fpu-forwarding-2.s`
Six single-instruction regions compare integer-to-FP conversions (`vcvtsi2s{s,d}`, legacy `cvtsi2s{s,d}`) against plain `movd/movq` into XMM. The study note is that conversions are modeled much slower (10-cycle latency, poor IPC) than raw moves (8-cycle latency, near-1 IPC), which makes this file useful when auditing transfer-path assumptions.
