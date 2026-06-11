# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/scalar-load-store.s

Source group: `group-007075-d52d72dc088d`
Grouped report: `Docs/researches/groups/group-007075-d52d72dc088d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/scalar-load-store.s`
- Purpose: full instruction-table regression for scalar integer and floating-point loads/stores on `sifive-x280`.
- Important configuration: `RUN:` uses `-instruction-tables=full -iterations=1`; loads (`lh/flh/lw/flw/ld/fld`) check as 3-cycle, may-load ops, while stores (`sh/fsh/sw/fsw/sd/fsd`) check as 1-cycle, may-store ops. Output also pins LLVM opcode names like `C_LWSP`, `C_LDSP`, `C_FLDSP`, `C_SWSP`, `C_SDSP`, and `C_FSDSP`.
- Dependencies: llvm-mca instruction-table formatting, load/store scheduling data, FileCheck.
- Integration role: ensures both scalar memory timing and opcode-name canonicalization are stable, including compressed-opcode selection in the reported LLVM opcode column.
- Risks: the source mnemonics are uncompressed, but several check lines expect compressed internal opcode names; this is correct per current tables but could surprise maintainers.
- Study notes: this file is especially useful for seeing how llvm-mca separates displayed assembly syntax from underlying LLVM opcode naming.
