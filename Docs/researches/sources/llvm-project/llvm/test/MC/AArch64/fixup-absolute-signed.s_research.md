# Research: sources/llvm-project/llvm/test/MC/AArch64/fixup-absolute-signed.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/fixup-absolute-signed.s`
Purpose: validates signed absolute chunk extraction for `movz/movk/movn` using symbolic constants defined before and after use. Key symbols are `#:abs_g2_s`, `#:abs_g1_s`, `#:abs_g0_s`, and `_nc` variants against negative values; integration is constant-evaluation fixup folding, with risk in sign extension and forward-reference consistency.
