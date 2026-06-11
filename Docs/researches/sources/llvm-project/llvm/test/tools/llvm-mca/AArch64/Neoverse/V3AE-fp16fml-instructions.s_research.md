# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V3AE-fp16fml-instructions.s

Source group: `group-007052-c7dd11fa722d`
Grouped report: `Docs/researches/groups/group-007052-c7dd11fa722d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V3AE-fp16fml-instructions.s`
- Purpose: checks instruction-table modeling for FP16 fused multiply long / fused multiply-subtract long instruction families.
- Important symbols/config: covers `fmlal`, `fmlal2`, `fmlsl`, `fmlsl2` in lane-indexed and full-vector forms; `RUN` uses a shared `../Inputs/fp16fml-instructions.s`.
- Visible performance model: every listed form is `1` uOp, latency `4`, throughput `0.50`, with evenly split use of vector units `V3AEUnitV0/V1`.
- Dependencies/integration role: serves as a compact regression test for the FP16FML extension’s Neoverse-V3AE scheduling entries.
- Risks/study notes: because all variants are expected identical, this catches accidental asymmetry in backend tables. It does not test forwarding or any distinction between lower/upper-half accumulation beyond syntax coverage.
