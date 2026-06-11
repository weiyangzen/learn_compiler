# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1sb.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1sb.s`
Positive SVE-only `ldnf1sb` coverage. The file shows sign-extending results into `.h/.s/.d`, with base and `mul vl` addressing; study it as the non-fault counterpart to `ldff1sb`, but without scalar+vector or vector+immediate addressing variants.
