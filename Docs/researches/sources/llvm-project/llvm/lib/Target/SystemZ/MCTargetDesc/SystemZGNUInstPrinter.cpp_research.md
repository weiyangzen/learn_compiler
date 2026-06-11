# Research: sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZGNUInstPrinter.cpp

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZGNUInstPrinter.cpp`
Purpose: prints `MCInst`s in GNU SystemZ assembly syntax.

Important symbols/configuration: includes generated GNU asm writer; `printFormattedRegName` prefixes `%`; `printInst` delegates to generated `printInstruction` and then appends annotations.

Dependencies/integration: depends on `SystemZGNUInstPrinter.h` and generated writer tables. Used by asm printing/disassembly output paths.

Risks: behavior is mostly generated; handwritten part is syntax framing only.

Study notes: minimal wrapper around generated instruction formatting.
