# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld4d-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld4d-diagnostics.s`
Negative validation for `ld4d`. The same four-register-list rules apply, with scalar+scalar requiring `lsl #3`; important study notes are the distinct diagnostics for wrong vector count, mismatched suffixes, and non-sequential stride.
