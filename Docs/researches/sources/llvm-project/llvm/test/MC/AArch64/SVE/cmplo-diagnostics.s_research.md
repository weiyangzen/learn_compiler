# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cmplo-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmplo-diagnostics.s`
Negative assembler test for `cmplo` (unsigned-lower). It enforces restricted predicate use, `/z` predication, width rules, immediate range `[0,127]`, and movprfx sequencing diagnostics; study it with `cmphi` because the alias relationship is encoded through operand reversal.
