# Research: sources/llvm-project/llvm/test/MC/Mips/module-hardfloat.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/module-hardfloat.s`
- Purpose/coverage: checks that a sequence of `.module fp=xx`, `.module oddspreg`, `.module softfloat`, `.module hardfloat` ends with assembly output `.module hardfloat` and hard-float ABI flags.
- Notes: This is module-state precedence coverage. It verifies that later `.module` directives override prior FP mode selections in the emitted ABI metadata.
