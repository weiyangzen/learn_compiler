# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1sb.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1sb.s`
Positive SVE-only `ldff1sb` coverage. Important visible shapes are sign-extending results into `.h/.s/.d`, `[sp]` vs `[sp, xzr]` aliasing, scalar+scalar indexing, scalar+vector `uxtw`/`sxtw`, and vector+immediate `#31`; this is the first-fault signed-load analogue of `ldff1b`.
