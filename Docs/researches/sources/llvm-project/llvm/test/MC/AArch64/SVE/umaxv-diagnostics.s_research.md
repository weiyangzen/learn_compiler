# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/umaxv-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/umaxv-diagnostics.s`
Negative reduction test for `umaxv`, validating scalar destination class/width, rejecting vector destination `v0.2d`, enforcing restricted predicates, and checking `movprfx` hazards. The study takeaway is that horizontal max reduction chooses scalar destination width to match source element width.
