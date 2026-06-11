# Research: sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZHLASMInstPrinter.h

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZHLASMInstPrinter.h`
Purpose: declares the HLASM instruction printer specialization. Important symbols: inherits from `SystemZInstPrinterCommon`, overrides `getMnemonic`, `printInstruction`, `printInst`, and the private `printFormattedRegName`. Dependencies/integration: the generated asm writer uses this interface; `SystemZMCTargetDesc.cpp` selects it for syntax variant `AD_HLASM`. Risks/study notes: most operand semantics live in the common base, so HLASM/GNU divergence is intentionally isolated to mnemonic/reg formatting and final string cleanup.
