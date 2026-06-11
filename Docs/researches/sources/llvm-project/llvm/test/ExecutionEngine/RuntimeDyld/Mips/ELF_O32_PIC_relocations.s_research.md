# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/Mips/ELF_O32_PIC_relocations.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/Mips/ELF_O32_PIC_relocations.s`
Purpose: O32 PIC relocation suite. It tests absolute/data `R_MIPS_32`, `R_MIPS_PC32`, branch/call `R_MIPS_26` and `R_MIPS_PC16`, and `%hi/%lo` with and without addends for symbol `var+8`. Integration role: baseline O32 relocation behavior including addend handling. Study note: common symbol `var` is used to force interesting `%hi/%lo` computations.
