# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/condtion-code-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/condtion-code-diagnostics.s`
Single negative test for a misspelled alias, expecting a suggestion from `nfirst` to `nfrst`. Its role is diagnostic quality, and the filename typo itself is a minor maintenance hazard because it is easy to overlook in manifest scans.
