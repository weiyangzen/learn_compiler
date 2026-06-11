# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1b.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1b.s`
Positive `ldnt1b` test accepted under both `+sve` and `+sme`. It validates base `[x0]`, `mul vl` offsets, and scalar+scalar no-shift addressing for `.b` only, making it the successful-path proof of the result-type restrictions enforced in diagnostics.
