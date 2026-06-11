# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreAsmPrinter.cpp

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreAsmPrinter.cpp`
Implements the machine-code to textual XCore assembly printer. It owns custom emission for globals, function boundary directives, inline jump tables, and a few instruction spellings that bypass normal MC lowering.

Key behaviors: `emitGlobalVariable` emits `.cc_top/.cc_bottom`, ELF symbol attributes, optional `.globound` array-bound symbols, alignment, raw constant data, and 32-bit ABI padding for sub-32-bit scalars. `emitFunctionEntryLabel`/`emitFunctionBodyEnd` mark function boundaries through `XCoreTargetStreamer`. `emitInstruction` special-cases `ADD_2rus` with immediate zero into `mov`, and `BR_JT/BR_JT32` into `bru` plus inline jump-table text, otherwise lowering through `XCoreMCInstLower`.

Dependencies include `AsmPrinter`, `XCoreTargetStreamer`, `XCoreInstPrinter`, `XCoreMCInstLower`, `MachineJumpTableInfo`, and ELF/object-file support. Integration role: final textual assembly emission for the target.

Risks/study notes: several features are hard-failed rather than degraded (`AppendingLinkage`, TLS). The manual `emitRawText` paths mean some instruction spellings are not purely driven by MC tables and must be studied here for exact assembly syntax.
