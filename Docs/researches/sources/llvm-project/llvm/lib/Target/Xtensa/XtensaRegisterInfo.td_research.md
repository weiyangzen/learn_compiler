# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaRegisterInfo.td

Source group: `group-006639-bd99137d588a`
Grouped report: `Docs/researches/groups/group-006639-bd99137d588a_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaRegisterInfo.td`
- Defines Xtensa register metadata for TableGen: base register classes (`XtensaReg`, `ARReg`, `SRReg`, `URReg`, `FPReg`, `BReg`), concrete registers, DWARF numbers for GPR/FPRs, and allocatable register classes such as `AR`, `SR`, `UR`, `FPR`, and `BR`.
- Integration is backend-wide register description input for generated MC/codegen tables; notable details are custom allocation order, alternate names like `SP`=`a1`, grouped MAC16 regs (`MR01/MR23/MR`), and duplicate SR encoding aliases like `INTERRUPT`/`INTSET` at `226`, which is valid only if downstream code distinguishes mnemonic context carefully.
