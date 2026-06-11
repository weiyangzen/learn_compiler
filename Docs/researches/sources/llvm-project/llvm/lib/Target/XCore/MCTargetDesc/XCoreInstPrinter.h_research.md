# Research: sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/XCoreInstPrinter.h

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/XCoreInstPrinter.h`
Declares `XCoreInstPrinter`, the XCore `MCInstPrinter` subclass.

The interface exposes generated hooks (`getMnemonic`, `printInstruction`, `getRegisterName`) plus overrides for `printRegName` and `printInst`. Private helpers cover operand and inline jump-table printing.

Integration role: this header defines the MC text-printing contract used by `XCoreMCTargetDesc.cpp` and `XCoreAsmPrinter.cpp`. Study note: it is thin by design; nearly all semantics live in the `.cpp` and generated asm-writer output.
