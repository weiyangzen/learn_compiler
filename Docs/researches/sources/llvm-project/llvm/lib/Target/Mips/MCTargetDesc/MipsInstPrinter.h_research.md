# Research: sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsInstPrinter.h

Source group: `group-006529-d6b735219a11`
Grouped report: `Docs/researches/groups/group-006529-d6b735219a11_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsInstPrinter.h`
- Declares `MipsInstPrinter` and the MIPS condition-code enums used by the printer side.
- Public API includes generated mnemonic access, full instruction printing, alias printing hooks, and custom alias operand printing.
- Private helpers mirror the implementation’s formatting responsibilities: operand classes, immediates, memory, FCC, aliases, save/restore, and register lists.
- Integration role: MC text emission interface registered in `MipsMCTargetDesc.cpp`.
- Study note: moving `FPBranchCode`/`CondCode` here avoids a circular dependency between codegen and asm-printer libraries.
