# Research: sources/llvm-project/llvm/lib/Target/MSP430/MSP430MCInstLower.cpp

Source group: `group-006528-0de8d2524187`
Grouped report: `Docs/researches/groups/group-006528-0de8d2524187_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430MCInstLower.cpp`
Purpose: lower `MachineInstr` operands to `MCOperand`/`MCExpr` forms for asm/object emission. It handles globals, externals, jump tables, constant pools, block addresses, ignores implicit regs and reg masks, and currently supports only target flag `0`, so any future relocation flavors must extend these switch sites.
