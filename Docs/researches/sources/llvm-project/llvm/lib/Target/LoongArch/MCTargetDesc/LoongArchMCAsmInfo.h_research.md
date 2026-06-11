# Research: sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchMCAsmInfo.h

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchMCAsmInfo.h`
- Purpose: declares LoongArch-specific `MCSpecifierExpr` wrapper and asm-info class.
- Important symbols: `LoongArchMCExpr` with `RelaxHint`, `LoongArchMCAsmInfo`, `LoongArch::parseSpecifier`.
- Dependencies: `MCAsmInfoELF`, `MCExpr`, `MCContext`.
- Integration role: lets parser/code emitter carry relocation specifier plus a relaxation hint through MC expressions.
- Risks/study notes: `Specifier` is a raw `uint16_t`; code relies on ELF relocation numbers fitting and being interpreted consistently downstream.
