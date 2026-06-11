# Research: sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86ATTInstPrinter.cpp

Source group: `group-006611-57bdedbb4b24`
Grouped report: `Docs/researches/groups/group-006611-57bdedbb4b24_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86ATTInstPrinter.cpp`
- Purpose: prints `MCInst` objects in AT&T syntax, including aliases and a number of X86-specific mnemonic/rendering special cases.
- Important symbols: `printExprOperand`, `printRegName`, `printInst`, `printVecCompareInstr`, `printOperand`, `printMemReference`, `printSrcIdx`, `printDstIdx`, `printMemOffset`, `printU8Imm`, `printSTiRegOperand`; generated alias support via `X86GenAsmWriter.inc`.
- Behavior highlights: special-cases `CALLpcrel32` in 64-bit mode to print `callq`; rewrites `DATA16_PREFIX` to `data32` in 16-bit mode; decodes many compare immediates into mnemonic variants for scalar/vector compare families, including EVEX broadcast/mask formatting.
- Integration role: depends on MC instruction descriptors/TSFlags from `X86BaseInfo.h` and on comment emission helpers from `X86InstComments.h`; this is one of the user-visible assembly front ends for X86 MC.
- Risks/study notes: the compare-print logic is large and opcode-enumerative, so new compare instructions or new TSFlag combinations require manual coverage; symbolization short-circuiting in memory printing means textual output can deliberately omit raw addressing detail.
