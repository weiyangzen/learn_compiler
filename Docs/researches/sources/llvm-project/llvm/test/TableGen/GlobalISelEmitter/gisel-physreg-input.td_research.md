# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/gisel-physreg-input.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/gisel-physreg-input.td`
Purpose: exercises physical registers in normal operands, nested matched instructions, duplicated physreg copies, and operand-name collisions with physreg names. Important symbols are `SPECIAL`, `R0`, `Special32`, and patterns like `MULM_PHYS`/`MULMR0_PHYS`; risks are missing COPY scaffolding for physregs, duplicating the wrong source, or confusing a named operand with a fixed physreg use.
