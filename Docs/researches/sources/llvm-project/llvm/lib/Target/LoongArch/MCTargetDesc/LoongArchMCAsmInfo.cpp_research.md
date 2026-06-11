# Research: sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchMCAsmInfo.cpp

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchMCAsmInfo.cpp`
- Purpose: defines LoongArch asm syntax properties and `%specifier(expr)` handling.
- Important symbols: `LoongArchMCExpr::create`, `getLoongArchSpecifierName`, `LoongArch::parseSpecifier`, `LoongArchMCAsmInfo::printSpecifierExpr`.
- Dependencies: large table of `ELF::R_LARCH_*` specifier names, `MCAsmInfoELF`, `Triple`.
- Integration role: assembler/parser-facing mapping between textual modifiers like `%abs_hi20` and internal relocation specifiers; also sets directives (`.word`, `.dword`, `.space`) and DWARF behavior.
- Risks: specifier mapping is duplicated in both parse and print directions; omissions or mismatches will make assembly round-tripping fail.
