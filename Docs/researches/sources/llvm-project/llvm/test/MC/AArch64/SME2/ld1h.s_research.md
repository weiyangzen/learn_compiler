# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/ld1h.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ld1h.s`
This file positively tests `ld1h` with the same shape as the other `ld1*` files, using `lsl #1` for register-offset addressing and `mul vl` for scaled immediate addressing. It covers two- and four-register grouped loads predicated by `pnN/z`. The risk is mostly copy-heavy maintenance across element sizes, but that duplication is intentional to catch size-specific encoder regressions.
