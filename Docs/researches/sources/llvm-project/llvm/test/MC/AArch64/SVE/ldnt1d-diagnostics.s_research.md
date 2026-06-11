# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1d-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1d-diagnostics.s`
Negative diagnostics for non-temporal doubleword loads `ldnt1d`. It rejects `.b/.h/.s` results, enforces `mul vl` range `[-8, 7]`, restricts predicates and vector-list shape, and rejects `movprfx` before the scalar+scalar `lsl #3` form.
