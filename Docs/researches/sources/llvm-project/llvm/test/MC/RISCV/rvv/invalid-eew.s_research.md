# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/invalid-eew.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/invalid-eew.s`
Purpose: negative coverage for 64-bit indexed load/store EEW instructions on `riscv32` with only `+zve32x`. Important symbols are the `*ei64` gather/scatter and segmented variants, all expected to complain that `V` or `Zve64x` plus RV64I base are required. Integration role: validates feature gating that combines vector extension level with XLEN requirements. Risk/study note: the file is large because it enumerates every indexed/segmented 64-bit EEW spelling, protecting against accidental partial enablement.
