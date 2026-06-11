# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZConstantPoolValue.h

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZConstantPoolValue.h`
Purpose: declaration of SystemZ constant-pool value wrapper. Important symbols: `SystemZCPModifier` enum (`TLSGD`, `TLSLDM`, `DTPOFF`, `NTPOFF`) and accessors for `GlobalValue` plus modifier. Dependencies/integration: `SystemZAsmPrinter::emitMachineConstantPoolValue` maps these modifiers to MC specifiers for final emission. Risks/study notes: scope is intentionally narrow; only TLS/module-offset style entries are represented here.
