# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.8a-mops-diagnostics.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.8a-mops-diagnostics.s`
Negative semantic test for FEAT_MOPS and MTE-aware `setg*` forms. It enforces distinct register operands for `cpy*`/`set*`, bans `sp` in all operand positions, and constrains where `xzr` may appear. Integration-wise this is the diagnostic complement to the huge positive `mops` file; risk is semantic-message brittleness because custom diagnostics are asserted verbatim.
