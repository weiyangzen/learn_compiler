# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1d.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1d.s`
Purpose: positive encode/decode coverage for common `ld1d` forms: contiguous load, `mul vl`, and scalar+scalar `lsl #3` addressing. Important symbols: canonical vector-list printing and shared SVE/SME acceptance. Integration role: baseline regression suite for 64-bit contiguous loads. Risks/study notes: gather/vector-base forms are intentionally split into the SVE-only file.
