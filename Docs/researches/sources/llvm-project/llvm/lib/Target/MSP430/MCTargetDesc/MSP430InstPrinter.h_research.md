# Research: sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/MSP430InstPrinter.h

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/MSP430InstPrinter.h`
Declares the MSP430 inst printer and its custom operand-print helpers. Compared with M68k, it is simpler and does not use a shared memory-printer template. It mainly exposes the printing surface needed by generated asm-writer code.
