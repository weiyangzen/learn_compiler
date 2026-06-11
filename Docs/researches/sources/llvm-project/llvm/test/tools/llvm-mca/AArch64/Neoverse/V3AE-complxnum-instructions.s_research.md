# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V3AE-complxnum-instructions.s

Source group: `group-007052-c7dd11fa722d`
Grouped report: `Docs/researches/groups/group-007052-c7dd11fa722d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V3AE-complxnum-instructions.s`
- Purpose: validates instruction-table costs for AArch64 complex-number SIMD instructions on Neoverse V3AE.
- Important symbols/config: `fcadd` and `fcmla` forms with rotation immediates `#0/#90/#270`; `RUN` uses `-instruction-tables` against `../Inputs/complxnum-instructions.s`.
- Visible performance model: `fcadd` is `1` uOp, latency `2`, throughput `0.50`; `fcmla` is `1` uOp, latency `4`, throughput `0.50`. All pressure lands on vector units `V3AEUnitV0/V1`.
- Dependencies/integration role: this is a narrow scheduling-regression test for the complex arithmetic subset of the AArch64 backend’s Neoverse-V3AE model.
- Risks/study notes: only table data is checked, so operand forwarding and hazard behavior are out of scope here. Main takeaway is that `fcmla` is modeled as strictly more expensive than `fcadd`, while lane and full-vector forms keep the same port usage.
