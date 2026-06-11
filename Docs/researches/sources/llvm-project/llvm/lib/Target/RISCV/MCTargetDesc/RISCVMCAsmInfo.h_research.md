# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVMCAsmInfo.h

Source group: `group-006561-6774a3f0944b`
Grouped report: `Docs/researches/groups/group-006561-6774a3f0944b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVMCAsmInfo.h`
Declares the ELF and Darwin asm-info classes plus the `RISCV::Specifier` namespace contract used by parser/printer/code-emitter code. The specifier enum mixes pseudo-specifiers (`S_LO`, `S_PCREL_HI`, `S_CALL_PLT`, `S_QC_ABS20`) with literal relocation numbers above `FirstTargetFixupKind`; `parseSpecifierName` and `getSpecifierName` are the central string bridge. Integration role is shared syntax/relocation tagging for `MCSpecifierExpr`. Risk is subtle encoding overlap: callers must know which specifiers are literal relocation codes versus abstract aliases requiring further fixup selection.
