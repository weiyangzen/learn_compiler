# Research: sources/llvm-project/llvm/lib/Target/MSP430/MSP430AsmPrinter.cpp

Source group: `group-006528-0de8d2524187`
Grouped report: `Docs/researches/groups/group-006528-0de8d2524187_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430AsmPrinter.cpp`
Purpose: prints MSP430 asm syntax and lowers `MachineInstr` to `MCInst` for streaming. Important behavior includes special handling of global-address prefixes to avoid assembler miscompiles, `printSrcMemOperand` rules for `SR`/`PC`-relative syntax, predicate verification before emission, and `EmitInterruptVectorSection` for `interrupt`-annotated functions; the high-risk area is target-specific syntax correctness around globals and ISR section emission.
