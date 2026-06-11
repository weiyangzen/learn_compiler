# Research: sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/MSP430InstPrinter.cpp

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/MSP430InstPrinter.cpp`
Prints MSP430 `MCInst` objects to assembly, including PC-relative branch syntax, memory operands, indirect/post-increment forms, and condition-code suffixes. Key methods are `printPCRelImmOperand`, `printSrcMemOperand`, `printIndRegOperand`, `printPostIndRegOperand`, and `printCCOperand`; a subtle rule is the special `&` prefix when the base register is `SR` for absolute addressing. Integration risk is syntax fidelity: comments note msp430-as can silently miscompile if displacement expressions are printed with the wrong prefixing.
