# Research: sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcMCExpr.cpp

Source group: `group-006586-a156cefe5a27`
Grouped report: `Docs/researches/groups/group-006586-a156cefe5a27_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcMCExpr.cpp`
- Purpose: maps between textual SPARC relocation modifier names and ELF relocation specifiers.
- Important symbols: `Sparc::getSpecifierName`, `Sparc::parseSpecifier`.
- Dependencies/integration: used by asm parsing, asm printing, and `SparcMCAsmInfo::printSpecifierExpr`.
- Risks: several different relocation kinds intentionally print as the same textual modifier (`PC22`, `GOT22`, `HI22` all map to `"hi"`; similarly for low forms), so round-tripped assembly may not preserve the original spelling.
- Study notes: supports GNU-style aliases like `uhi` and `ulo`, and includes TLS/GOTDATA modifier namespaces.
