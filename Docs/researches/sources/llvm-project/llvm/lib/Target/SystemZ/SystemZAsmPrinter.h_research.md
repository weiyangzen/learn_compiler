# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZAsmPrinter.h

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZAsmPrinter.h`
Purpose: declaration of the SystemZ asm printer and its z/OS state. Important symbols: `CallType` enum for XPLINK no-op call tagging, `AssociatedDataAreaTable`, deferred `PPA1Info` records, alias map `GOAliasMap`, and overrides for instruction emission, constant pools, ctor/dtor lists, asm operands, and file/function boundary hooks. Dependencies/integration: extends `AsmPrinter`, depends on `SystemZTargetStreamer`, `SystemZMCInstLower`, stack maps, and target machine/subtarget state. Risks/study notes: the class owns most per-module z/OS metadata accumulation; lifecycle ordering between start-of-file, per-function collection, and end-of-file emission matters.
