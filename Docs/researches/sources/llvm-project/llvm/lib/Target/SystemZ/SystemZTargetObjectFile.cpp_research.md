# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZTargetObjectFile.cpp

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZTargetObjectFile.cpp`
- Purpose: provides the ELF debug-TLS symbol expression for SystemZ.
- Important symbols/config: `SystemZELFTargetObjectFile::getDebugThreadLocalSymbol()` returns `MCSymbolRefExpr` tagged with `SystemZ::S_DTPOFF`.
- Dependencies/integration: plugs into `TargetLoweringObjectFile` debug info emission for TLS locations.
- Risks: behavior is ELF-only; z/OS/GOFF uses different lowering selected elsewhere.
- Study notes: tiny file, but ABI-relevant because debug TLS references need the right target specifier.
