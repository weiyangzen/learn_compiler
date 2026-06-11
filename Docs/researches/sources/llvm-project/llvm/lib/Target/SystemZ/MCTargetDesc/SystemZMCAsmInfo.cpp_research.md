# Research: sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZMCAsmInfo.cpp

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZMCAsmInfo.cpp`
Purpose: target asm-info definitions for ELF and GOFF/HLASM dialects. Important symbols/configuration: ELF sets GNU dialect, DWARF CFI, `.quad`, `.space`, and BSS section behavior; GOFF sets HLASM dialect, comment string `*`, `UsesSetToEquateSymbol`, `IsHLASM`, `ExceptionHandling::ZOS`, and accepts `#` in identifiers. GOFF-specific logic also prints specifier expressions as `AD/QD/RD/VD(...)` and propagates specifiers through relocatable evaluation. Dependencies/integration: paired with `SystemZMCAsmInfo.h` enums and selected by `createSystemZMCAsmInfo` in `SystemZMCTargetDesc.cpp`. Risks/study notes: specifier handling is z/OS-specific ABI glue; unsupported specifiers deliberately `llvm_unreachable`.
