# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmgt-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmgt-diagnostics.s`
Negative counterpart for `fcmgt`, again rejecting `.b` predicate results, enforcing `#0.0` for immediate forms, and checking movprfx sequencing. This keeps parser behavior aligned within the FP compare family.
