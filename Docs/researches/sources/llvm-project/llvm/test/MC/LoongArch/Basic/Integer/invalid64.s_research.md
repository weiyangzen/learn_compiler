# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/invalid64.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/invalid64.s`
LA64-specific negative suite for 64-bit immediates, bitfield widths, 64-bit loads/stores, and atomic operand constraints. Important checks include `alsl.wu/d`, `bytepick.d`, 6-bit shift immediates, `lu52i.d`, `ldptr/stptr`, `pcaddu18i`, and the rule that atomic `$rd` must differ from `$rk/$rj`; it integrates as LA64-only assembler constraint coverage. Risk is again diagnostic brittleness, but the grouped comments make it a good rule catalog.
