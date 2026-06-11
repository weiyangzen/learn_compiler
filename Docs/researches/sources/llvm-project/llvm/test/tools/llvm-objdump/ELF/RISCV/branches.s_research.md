# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/branches.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/branches.s`
Purpose: checks symbolized branch/jump/call targets for many RISC-V forms, including compressed branches and far calls, with `-M no-aliases`. Key symbols are `foo`, `.Llocal`, `bar`, `far`; important instructions include `beq*`, `c.beqz`, `jal`, `c.jal`, `c.j`, `call`, `jalr`. Integration role is target computation and alias suppression; risk is compressed-instruction formatting drift.
