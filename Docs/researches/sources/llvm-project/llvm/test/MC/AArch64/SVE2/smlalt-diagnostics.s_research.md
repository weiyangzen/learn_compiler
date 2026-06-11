# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlalt-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlalt-diagnostics.s`
Negative MC test for `smlalt` with the same indexed-lane structure as `smlalb`, but for the top-half multiply-accumulate variant. Important checks are invalid indexed register classes, lane limits, illegal element widths, and predicated `movprfx` unpredictability; this is a parser/diagnostic regression test whose sharp edge is exact wording dependence.
