# Research: sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/XCoreInstPrinter.cpp

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/XCoreInstPrinter.cpp`
Implements assembly printing from `MCInst` to XCore textual syntax. It relies on generated mnemonic/format routines and provides custom printing for operands and certain unsupported inline jump-table pseudo forms.

Important symbols are `printRegName` (lowercases register names), `printInst` (generated printer + annotations), `printOperand`, and `printExpr`, which assumes symbol or symbol-plus-constant expressions and emits `sym+offset` syntax. `printInlineJT` and `printInlineJT32` deliberately hard-fail via `report_fatal_error`, so these pseudo forms are not expected at pure MCInst-printing time.

Dependencies include generated `XCoreGenAsmWriter.inc`, `MCExpr` hierarchy, and `MCInstPrinter`. Integration role: it is the MC-layer pretty-printer used by assembly emission and tooling.

Risks/study notes: `printExpr` asserts a very narrow expression shape, so new relocation/expr forms would require extending this file. The fatal inline-JT hooks show that higher layers are expected to textualize those pseudos before lowering to plain `MCInst`.
