# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld4b-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld4b-diagnostics.s`
Negative diagnostics for four-register `ld4b`. Visible parser rules are `mul vl` multiples of 4 in `[-32, 28]`, no-shift scalar+scalar addressing, `p0..p7`, exactly four sequential `.b` registers, explicit “invalid number of vectors” rejection, and the `movprfx` unpredictability diagnostic.
