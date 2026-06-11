# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshl.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshl.s`
Positive MC regression for `sqshl` across predicated register-shift forms and predicated immediate-shift forms, with endpoint immediates for each width. It exercises `--no-print-imm-hex` stability, feature gating, non-SVE2 unknown decode, and legal `movprfx` adjacency for both subformats; main risk is high brittleness because many encoding lanes are pinned in one file.
