# Research: sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZInstPrinterCommon.cpp

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZInstPrinterCommon.cpp`
Purpose: shared operand/address/condition-code printing helpers used by both GNU and HLASM printers. Important symbols: `printAddress` emits `disp(index,base)`-style operands, the templated `printUImmOperand`/`printSImmOperand` validate widths with `isUInt`/`isInt`, `printPCRelOperand` and `printPCRelTLSOperand` handle branch immediates and TLS call markers, and helpers cover the SystemZ addressing families (`BD`, `BDX`, `BDL`, `BDR`, `BDV`, `LXA`). Dependencies/integration: depends on `MCAsmInfo::printExpr`, `MCOperand`, `MCSymbolRefExpr`, and SystemZ TLS specifiers from `SystemZMCAsmInfo.h`. Risks/study notes: assertions enforce encoding ranges rather than recovering; condition names in `printCond4Operand` are encoded positionally and exclude values 0 and 15 by design.
