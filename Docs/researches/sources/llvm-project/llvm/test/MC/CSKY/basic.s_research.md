# Research: sources/llvm-project/llvm/test/MC/CSKY/basic.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/CSKY/basic.s`
Purpose: broad 32-bit CSKY ISA coverage with matching negative diagnostics. Important instructions span arithmetic, loads/stores, shifts, branches, barriers, system ops, and register-range forms; integration is the main CSKY MC layer, with risk around immediate-range validation, register-sequence rules, and mnemonic aliases like `ldq32/stq32`.
