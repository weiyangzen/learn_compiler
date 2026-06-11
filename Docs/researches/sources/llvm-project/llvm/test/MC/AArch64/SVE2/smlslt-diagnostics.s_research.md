# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlslt-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlslt-diagnostics.s`
Negative parser test for `smlslt`, mirroring `smlslb` but for the top-half source selection. Important symbols are the `CHECK` lines for lane ranges and `movprfx` unpredictability; integration role is strict assembler diagnostic regression, with limited coverage beyond the shown operand classes.
