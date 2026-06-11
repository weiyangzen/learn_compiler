# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmin-diagnostics.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmin-diagnostics.s`
- Negative test for `fmin`, symmetric with `fmax-diagnostics.s`.
- Immediate form only accepts `0.0` or `1.0`; also checks tied operands, invalid widths, and invalid restricted predicates.
- Study note: this is another good place to see LLVM’s exact floating-literal validation messages.
