# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V3AE-fptoint-instructions.s

Source group: `group-007052-c7dd11fa722d`
Grouped report: `Docs/researches/groups/group-007052-c7dd11fa722d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V3AE-fptoint-instructions.s`
- Purpose: validates instruction-table entries for vector floating-point rounding-to-integer style operations `frint32*` and `frint64*`.
- Important symbols/config: covered mnemonics are `frint32x`, `frint32z`, `frint64x`, `frint64z` over `v0.2d`, `v0.2s`, and `v0.4s`; `RUN` uses `../Inputs/fptoint-instructions.s`.
- Visible performance model: `2d` and `2s` forms are `1` uOp, latency `3`, throughput `1.00`; `4s` forms expand to `2` uOps, latency `4`, throughput `2.00`. Resource pressure is entirely on `V3AEUnitV0`.
- Dependencies/integration role: regression guard for SIMD FP-to-int rounding costs in the Neoverse-V3AE machine model.
- Risks/study notes: this is table-only coverage, so dependency behavior is untested. The standout modeling choice is that `4s` vectors are explicitly split into two uOps while the narrower forms are not.
