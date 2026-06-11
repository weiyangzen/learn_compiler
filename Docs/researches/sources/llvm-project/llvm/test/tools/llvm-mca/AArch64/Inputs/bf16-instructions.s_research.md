# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/bf16-instructions.s

Source group: `group-007032-d82ae04ebd5e`
Grouped report: `Docs/researches/groups/group-007032-d82ae04ebd5e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/bf16-instructions.s`
This file is a minimal BF16 extension sample covering conversion (`bfcvt`, `bfcvtn`, `bfcvtn2`), dot-product (`bfdot`), fused multiply-accumulate long forms (`bfmlalb`, `bfmlalt`), and matrix multiply-accumulate (`bfmmla`). It exercises both vector-vector and lane-indexed encodings, which is useful for assembler/parser and `llvm-mca` feature gating. Coverage is intentionally narrow, so it is good for “feature exists and basic forms decode” testing, but it will not catch missing alternate register shapes or scheduling differences across more variants.
