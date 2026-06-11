# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V2-complxnum-instructions.s

Source group: `group-007046-bfe362bd1e8c`
Grouped report: `Docs/researches/groups/group-007046-bfe362bd1e8c_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V2-complxnum-instructions.s`
Purpose: regression test for complex-number FP instruction scheduling on Neoverse-V2.

Important symbols/configuration: `RUN` uses `-instruction-tables` with `../Inputs/complxnum-instructions.s`. Checked instructions are `fcadd` and `fcmla` in both vector-width and lane forms.

Dependencies/integration role: validates the AArch64 Neoverse-V2 model used by `llvm-mca` for complex arithmetic instructions.

Risks/study notes: narrow coverage but high sensitivity to scheduler tweaks. `fcadd` is modeled at latency `2` / throughput `0.25`; `fcmla` is latency `4` / throughput `0.25`. Resource usage is evenly striped across vector units `V0..V3`, with no scalar or memory-unit pressure.
