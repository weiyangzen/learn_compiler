# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmlt-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmlt-diagnostics.s`
Negative test for `fcmlt`, same structure as `fcmle-diagnostics.s`: invalid `.b` predicate-result forms, zero-literal requirement, and movprfx restrictions. It protects the less-than alias surface over `fcmgt`.
