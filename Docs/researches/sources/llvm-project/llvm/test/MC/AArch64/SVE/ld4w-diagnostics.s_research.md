# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld4w-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld4w-diagnostics.s`
Negative parser coverage for `ld4w`. The visible rules are multiple-of-4 `mul vl` offsets, required `lsl #2` scalar+scalar mode, `p0..p7`, exactly four sequential `.s` registers, and rejection of wrong counts or non-sequential stride; diagnostic wording is the brittle part.
