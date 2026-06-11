# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1w.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1w.s`
Positive SVE-only `ldff1w` regression. Visible legal results are `.s` and `.d`, with base `[sp]`, `[sp, xzr, lsl #2]` aliasing, scalar+scalar `lsl #2`, scalar+vector addressing, and vector+immediate `#124`; the file also shows the two result widths share much of the addressing grammar but not the same encodings.
