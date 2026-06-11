# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/smin-diagnostics.s

Source group: `group-006720-9e2d1e549f6d`
Grouped report: `Docs/researches/groups/group-006720-9e2d1e549f6d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smin-diagnostics.s`
- Purpose: negative diagnostics for SME2 `smin`, mirroring `smax`.
- Important symbols/config: exact-error test under `+sme2`.
- Dependencies/coverage: malformed vector lists, pair alignment for `.d`, restricted scalar source register range, and suffix mismatch are all exercised.
- Integration role, risks, study notes: this verifies that `smin` shares the same operand-validation rules as `smax`; its value is mostly in preventing parser regressions and accidental diagnostic drift.
