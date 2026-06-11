# Research: sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZTargetStreamer.h

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZTargetStreamer.h`
Purpose: declares SystemZ-specific target streamers for generic, GOFF, HLASM, ELF, and GNU text modes. Important symbols: `EXRLTargets2Sym` map with custom comparator deduplicates EXRL target instructions, virtual hooks cover `.machine`, external names, word-difference expressions, and ADA attachment; GOFF/HLASM variants set external names and ADA on `MCSymbolGOFF`/`MCSectionGOFF`. Dependencies/integration: attached to `MCStreamer` via `SystemZMCTargetDesc.cpp`; used heavily by `SystemZAsmPrinter` for z/OS metadata emission. Risks/study notes: comparator hardcodes the operand layout of EXRL target `MCInst`s and asserts it, so instruction-shape changes must update this code.
