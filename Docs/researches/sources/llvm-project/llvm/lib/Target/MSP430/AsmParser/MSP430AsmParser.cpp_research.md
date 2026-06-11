# Research: sources/llvm-project/llvm/lib/Target/MSP430/AsmParser/MSP430AsmParser.cpp

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/AsmParser/MSP430AsmParser.cpp`
Implements a full target asm parser: register parsing, mnemonic matching, jump-condition pseudo-mnemonics, directives, operand classification, and some operand-class repair (`GR16` to `GR8`). Important symbols are `MSP430AsmParser`, nested `MSP430Operand`, `parseJccInstruction`, `ParseOperand`, `.refsym` handling, and matcher glue from `MSP430GenAsmMatcher.inc`. Integration role is front-end assembly ingestion; risks include many target-specific syntax quirks, silent destination-side emulation of `@rd` as `0(rd)`, and constant-generator special cases that must stay aligned with encoding/printing/disassembly logic.
