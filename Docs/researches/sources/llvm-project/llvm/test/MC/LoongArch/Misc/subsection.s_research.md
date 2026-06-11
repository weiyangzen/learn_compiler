# Research: sources/llvm-project/llvm/test/MC/LoongArch/Misc/subsection.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Misc/subsection.s`
Purpose: negative test for `.subsection` expressions that depend on label differences, especially when relaxation makes the value non-constant. Important behavior: with `-relax`, some expressions become concrete signed offsets and can fail range checks; with `+relax`, the same expressions must often fail earlier as “cannot evaluate subsection number.” Role: guards assembler constant-folding rules around relaxable code. Study note: this file explains why subsection arithmetic in code sections is relaxation-sensitive.
