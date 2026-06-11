# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/int-to-fpu-forwarding-2.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/int-to-fpu-forwarding-2.s`
Purpose: compares slow scalar integer-to-FP conversion/move-to-XMM forms across six isolated regions. `vcvtsi2s{s,d}` and legacy `cvtsi2s{s,d}` are all checked at 2 uOps / 14 latency / 2003 total cycles, while `movd` and `movq` are materially cheaper at 11 latency / 512 total cycles. Integration role is forwarding-path differentiation; study note: this file is best read as “conversion path vs raw move path”.
