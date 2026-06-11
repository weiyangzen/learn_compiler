# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/rdvl-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/rdvl-diagnostics.s`
Negative parser test for `rdvl`; it validates the signed immediate range `[-32, 31]` and rejects register operands in the immediate slot. This anchors a scalar-immediate-only syntax path; risk is narrow coverage of destination register legality.
