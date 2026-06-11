# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1b.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1b.s`
Purpose: positive encode/decode coverage for common `ld1b` contiguous and scalar-indexed forms, including canonicalization from `z0.b` to `{ z0.b }`. Important symbols: widening destination widths `.b/.h/.s/.d`, `mul vl` addressing, scalar+scalar addressing, and standard SVE/SME/unknown checks. Integration role: main regression suite for byte loads available in both SVE and SME streaming mode. Risks/study notes: syntax canonicalization is prominent here, so printer changes can be noisy.
