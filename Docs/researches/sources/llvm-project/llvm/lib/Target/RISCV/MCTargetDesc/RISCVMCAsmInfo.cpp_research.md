# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVMCAsmInfo.cpp

Source group: `group-006561-6774a3f0944b`
Grouped report: `Docs/researches/groups/group-006561-6774a3f0944b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVMCAsmInfo.cpp`
Initializes assembler syntax/properties for ELF and Darwin, and customizes specifier-expression printing plus DWARF FDE symbol expressions. `RISCVMCAsmInfo::getExprForFDESymbol` forces PC-relative FDE initial-location references to use `R_RISCV_32_PCREL` instead of a generic symbol subtraction pair, specifically to coexist with linker relaxation; both ELF and Darwin `printSpecifierExpr` print `%specifier(expr)` except for `S_None`/`S_CALL_PLT`. Dependencies are DWARF/ELF constants, `MCSpecifierExpr`, and target triple info. Important study note: unwind-info relocation policy is deliberately non-generic here because relaxation breaks the usual ADD/SUB model.
