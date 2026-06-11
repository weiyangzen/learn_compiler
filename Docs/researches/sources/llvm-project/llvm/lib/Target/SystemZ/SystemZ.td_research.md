# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZ.td

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZ.td`
Purpose: top-level TableGen target description stitching together subtarget, register, calling-convention, operand, pattern, and instruction files. Important symbols/configuration: defines one parser with two syntax variants (`gnu`, `hlasm`), two asm writers, target `SystemZInstrInfo`, and `RemapAllTargetPseudoPointerOperands<ADDR64Bit>`. Dependencies/integration: generates large parts of MC/codegen infrastructure consumed by the C++ files here, especially printers, code emitter helpers, register/instruction enums, and subtarget info. Risks/study notes: the dual parser/writer setup is the root of GNU-vs-HLASM branching elsewhere.
