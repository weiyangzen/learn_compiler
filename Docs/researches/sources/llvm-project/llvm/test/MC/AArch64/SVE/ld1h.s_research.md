# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1h.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1h.s`
Purpose: positive encode/decode coverage for shared `ld1h` contiguous and scalar-indexed forms. Important symbols: widening destination widths `.h/.s/.d`, `mul vl` addressing, `lsl #1` scalar indexing, and canonical vector-list printing. Integration role: main regression file for halfword loads accepted in both SVE and SME. Risks/study notes: compare against `ld1b.s`/`ld1d.s` for the common canonicalization pattern and size-scaled addressing bits.
