# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fvdot.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fvdot.s`
This positive file tests `fvdot` into `za.s` with `vgx2` source lists and indexed halfword lanes. It validates the normalized print form, explicit versus omitted `vgx2`, lane encodings, and selector offsets. Study-wise, this is a compact example of an SME2 instruction whose legal operand space is intentionally narrower than the broader `fmls`/`fmlsl` families.
