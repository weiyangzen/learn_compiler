# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st1w-sve-only.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1w-sve-only.s`
SVE-only legality test for `st1w` forms excluded from streaming SME, with positive encode/disassemble checks and negative missing-feature assertions. Visible configuration anchors `.s` and `.d` scalar+vector address forms using `uxtw|sxtw`, optional `#2`, bare `.d`, and `lsl #2`, plus vector-base immediate forms; it integrates as a feature-gating regression for MC’s mode checks.
