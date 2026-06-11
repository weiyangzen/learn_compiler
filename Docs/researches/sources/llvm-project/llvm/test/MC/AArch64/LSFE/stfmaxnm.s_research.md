# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfmaxnm.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfmaxnm.s`
Positive encoding suite for `stfmaxnm`/`stbfmaxnm` and their `l` variants. Important details are exact byte encodings and legal precision coverage, especially that BF16 forms stay half-width only. Integration role is binary-level regression for the store maximum-number family.
