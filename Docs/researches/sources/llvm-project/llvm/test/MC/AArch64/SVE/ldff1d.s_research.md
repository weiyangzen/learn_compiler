# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1d.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1d.s`
Positive SVE-only regression for `ldff1d`. Important visible cases are `[sp]` vs `[sp, xzr, lsl #3]` aliasing, scalar+scalar `lsl #3`, scalar+vector `.d` with `lsl/uxtw/sxtw #3`, and vector+immediate `#248`; this integrates the full MC pipeline for the widest first-fault element size.
