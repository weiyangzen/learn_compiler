# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V2-fptoint-instructions.s

Source group: `group-007046-bfe362bd1e8c`
Grouped report: `Docs/researches/groups/group-007046-bfe362bd1e8c_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V2-fptoint-instructions.s`
Purpose: regression test for floating-point round-to-integer style instructions in the Neoverse-V2 `llvm-mca` model.

Important symbols/configuration: `RUN` uses `../Inputs/fptoint-instructions.s`; the file checks `frint32x`, `frint32z`, `frint64x`, and `frint64z` across `v0.2d`, `v0.2s`, and `v0.4s`.

Dependencies/integration role: guards AArch64 FP-to-int rounding scheduling metadata for the Neoverse-V2 target.

Risks/study notes: limited to table data, not dependency behavior. The `2d` and `2s` forms are `1` uOp, latency `3`, throughput `0.50`; the `4s` forms expand to `2` uOps, latency `4`, throughput `1.00`. Resource pressure is concentrated on `V0` and `V2` only, unlike the more evenly distributed vector tests elsewhere.
