# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/fa64-implies-sve2.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/fa64-implies-sve2.s`
A very targeted feature-implication test: `+sme-fa64` must imply enough SVE2 support for `ldnt1sh z0.s, p0/z, [z1.s]` to assemble. No encoding bytes are checked; the goal is feature inheritance only. Integration role is backend feature-flag dependency validation.
