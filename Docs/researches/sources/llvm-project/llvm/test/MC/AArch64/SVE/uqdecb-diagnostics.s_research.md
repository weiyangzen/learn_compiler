# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecb-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecb-diagnostics.s`
Negative MC test for `uqdecb` parser/diagnostic behavior under `-mattr=+sve`. It exercises invalid result registers, illegal extra register operands, bad `mul` immediates, and invalid predicate-pattern spellings; it depends on exact `llvm-mc` error text and line coupling, so wording churn or relaxed validation will break it.
