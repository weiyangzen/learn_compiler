# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sh-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sh-diagnostics.s`
Negative parser/diagnostic coverage for `ld1sh`. It pins operand rules visible here: `.h` result width rejected, `mul vl` immediate limited to `[-8, 7]`, predicates restricted to `p0..p7`, scalar+scalar requiring `lsl #1`, scalar+vector shift/extend forms requiring `#1` where applicable, vector+immediate indices being multiples of 2 in `[0, 62]`, and `movprfx` adjacency being flagged as unpredictable.
