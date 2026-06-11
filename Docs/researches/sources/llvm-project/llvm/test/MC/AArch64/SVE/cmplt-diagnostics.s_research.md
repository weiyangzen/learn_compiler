# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cmplt-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmplt-diagnostics.s`
Negative parser/validator coverage for signed `cmplt`. It verifies restricted predicates, `/z` use, width checks, signed immediate range `[-16,15]`, and movprfx sequencing errors, so it documents both operand legality and the assembler’s diagnostic contract.
