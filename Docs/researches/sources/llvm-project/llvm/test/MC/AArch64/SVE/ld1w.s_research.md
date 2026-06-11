# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1w.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1w.s`
Positive shared-form test for `ld1w` under SVE and SME. The file’s important visible cases are base loads, `mul vl` offsets, and scalar+scalar `lsl #2` addressing; its study value is as the legal counterpart to the stricter SVE-only and diagnostics files.
