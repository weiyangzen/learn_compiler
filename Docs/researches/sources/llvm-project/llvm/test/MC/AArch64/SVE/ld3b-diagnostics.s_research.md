# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld3b-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld3b-diagnostics.s`
Negative validation suite for three-register `ld3b`. It fixes visible rules around `mul vl` multiples of 3 in `[-24, 21]`, no-shift scalar+scalar addressing, `p0..p7`, and a vector list of exactly three sequential `.b` registers; the “same sequential stride” diagnostic is a key parser behavior here.
