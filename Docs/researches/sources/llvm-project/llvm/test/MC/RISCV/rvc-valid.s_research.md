# Research: sources/llvm-project/llvm/test/MC/RISCV/rvc-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvc-valid.s`
Core compressed-instruction encoding suite for `C`/`Zca`, covering loads/stores, jumps/branches, arithmetic-immediate forms, moves, logic, `c.lui`, `c.unimp`, and no-extension diagnostics. It is central integration coverage for compressed assembly/disassembly across RV32 and RV64; risk is breadth over depth, since immediate exhaustiveness is explicitly left TODO.
