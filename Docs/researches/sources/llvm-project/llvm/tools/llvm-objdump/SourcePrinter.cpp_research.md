# Research: sources/llvm-project/llvm/tools/llvm-objdump/SourcePrinter.cpp

Source group: `group-007208-f82e7f1a6b0c`
Grouped report: `Docs/researches/groups/group-007208-f82e7f1a6b0c_research.md`

## `sources/llvm-project/llvm/tools/llvm-objdump/SourcePrinter.cpp`
- Purpose: implements source interleaving and DWARF live-range annotations beside disassembly.
- Important symbols: `InlinedFunction`, `LiveVariable`, and `LiveElementPrinter` methods for range tracking (`addCompileUnit`, `update`, `printBetweenInsts`, `printAfterInst`, `printBoundaryLine`), plus `SourcePrinter::{printSourceLine, printLines, printSources, getLine, cacheSource}`.
- Dependencies: DWARF DIE/location APIs, compact DWARF expression rendering, demangling, `LLVMSymbolizer`, formatted/raw output streams, and global objdump toggles (`Demangle`, `DbgVariables`, `DbgInlinedFunctions`, `DbgIndent`, `Prefix`, `PrefixStrip`, `PrintLines`, `PrintSource`).
- Integration role: `llvm-objdump.cpp` creates one `SourcePrinter` per dump and one `LiveElementPrinter` per disassembly session; pretty-printers invoke them before/after instructions to show line info, source text, variable locations, and inline function boundaries.
- Risks: stateful column assignment is complex and sensitive to update ordering; missing or malformed DWARF is tolerated with warnings, but partially valid data may still produce sparse output. File caching uses source paths from debug info and can warn repeatedly per missing file only once thanks to `MissingSources`.
- Study notes: the core model is “live element ranges by address.” `update()` advances liveness per instruction, while `printBetweenInsts()` emits labels/expressions for newly live elements.
