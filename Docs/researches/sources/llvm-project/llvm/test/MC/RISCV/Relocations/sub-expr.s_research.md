# Research: sources/llvm-project/llvm/test/MC/RISCV/Relocations/sub-expr.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/Relocations/sub-expr.s`
Purpose: tests relocation emission for symbol subtraction in data directives when linker relaxation may change layout. Important globals/symbols are `G1`, `G2`, `G3`, `.L1`, `.L2`, `.L3`, and external `extern`; data emits `.dword/.word/.half/.byte` differences. Integration role: validates generation of `ADD*/SUB*` relocation pairs instead of fixed constants in relax mode, while no such data relocations appear without relaxation. Risk/study note: it demonstrates that even local symbol differences are not always foldable once relaxable code/alignment sits between them.
