# Research: sources/llvm-project/llvm/test/MC/RISCV/pseudo-jump-invalid.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/pseudo-jump-invalid.s`
Negative coverage for the `jump` pseudo-instruction target parser. It proves raw numbers, `%pcrel_lo(...)`, and unsupported target modifiers are rejected before lowering, so the important integration point is pseudo syntax validation.
