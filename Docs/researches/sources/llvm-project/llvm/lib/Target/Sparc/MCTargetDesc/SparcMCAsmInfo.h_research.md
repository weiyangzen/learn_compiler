# Research: sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcMCAsmInfo.h

Source group: `group-006586-a156cefe5a27`
Grouped report: `Docs/researches/groups/group-006586-a156cefe5a27_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcMCAsmInfo.h`
- Purpose: declaration of SPARC ELF asm-info class and relocation-specifier helpers.
- Important symbols: `SparcELFMCAsmInfo`, `Sparc::parseSpecifier`, `Sparc::getSpecifierName`.
- Dependencies/integration: shared by parser, printer, MC expr handling, and asm info registration.
- Study notes: the specifier parse/print helpers are the textual bridge between `%hi(sym)`-style asm and ELF relocation codes.
