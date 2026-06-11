# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVMCExpr.cpp

Source group: `group-006561-6774a3f0944b`
Grouped report: `Docs/researches/groups/group-006561-6774a3f0944b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVMCExpr.cpp`
Implements the string-to-specifier and specifier-to-string mapping for `%lo`, `%pcrel_hi`, TLS forms, TLSDESC forms, data-directive relocations like `%pltpcrel`, and Qualcomm `%qc.abs20`. It depends on `RISCVMCAsmInfo.h` for the specifier namespace and ELF relocation constants; integration role is the canonical parser/printer bridge for `MCSpecifierExpr`. Risk is straightforward but important: any new relocation spelling must be added symmetrically here and in downstream emitter/object-writer logic.
