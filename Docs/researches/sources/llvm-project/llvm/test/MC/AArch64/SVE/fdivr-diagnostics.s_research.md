# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fdivr-diagnostics.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fdivr-diagnostics.s`
- Negative test for reverse divide `fdivr`, structurally parallel to `fdiv-diagnostics.s`.
- Checks tied operand matching, invalid widths, and invalid restricted predicates.
- Risk is mainly drift between `fdiv` and `fdivr` diagnostic behavior; this file keeps those families aligned.
