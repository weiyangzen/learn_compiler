# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVInstPrinter.h

Source group: `group-006561-6774a3f0944b`
Grouped report: `Docs/researches/groups/group-006561-6774a3f0944b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVInstPrinter.h`
Interface for the printer, exposing all custom operand-formatting hooks referenced by TableGen asm-writer output. It inherits `MCInstPrinter`, declares `applyTargetSpecificCLOption`, register-name helpers, and printers for RISC-V-specific operands such as `printVTypeI`, `printRegList`, `printStackAdj`, and `printRegReg`. Integration is mostly generated-code-facing: `RISCVGenAsmWriter.inc` calls these methods by index/name. Risk is API shape drift with generated writer tables; signature changes here ripple into generated asm writer code.
