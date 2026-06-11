# Research: sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZInstPrinterCommon.h

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZInstPrinterCommon.h`
Purpose: shared base class declaration for SystemZ instruction printers. Important symbols: public `printAddress`/`printOperand`, virtual `printFormattedRegName`, protected operand-formatting helpers for immediate widths, addressing modes, PC-relative forms, and condition-mask suffixes. Dependencies/integration: extends `MCInstPrinter`; subclasses only need to provide register naming and generated mnemonic/instruction entry points. Risks/study notes: the API shape mirrors TableGen printer expectations, so helper signatures are part of the generated asm-writer contract.
