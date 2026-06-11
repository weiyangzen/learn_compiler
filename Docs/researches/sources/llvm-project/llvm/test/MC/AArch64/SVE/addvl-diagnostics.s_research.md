# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/addvl-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/addvl-diagnostics.s`
Negative parser test for `addvl`, identical in spirit to `addpl-diagnostics.s`: range `[-32,31]` and immediate-only operand class. It ensures the assembler does not accidentally accept general register third operands.
