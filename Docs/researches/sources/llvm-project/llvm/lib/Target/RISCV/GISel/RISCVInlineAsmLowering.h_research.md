# Research: sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVInlineAsmLowering.h

Source group: `group-006559-b66424a27b05`
Grouped report: `Docs/researches/groups/group-006559-b66424a27b05_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVInlineAsmLowering.h`
- Purpose: declaration of `RISCVInlineAsmLowering`, the GlobalISel inline-asm lowering hook for RISC-V.
- Important symbols:
  - Inherits `InlineAsmLowering`.
  - Constructor takes `const TargetLowering *TLI`.
  - Overrides `lowerAsmOperandForConstraint`.
- Integration role:
  - Defines the target hook point used when GISel converts IR inline asm operands into MIR `INLINEASM` operands.
- Risks/study notes:
  - Header is intentionally minimal; all target semantics live in the `.cpp`.
  - Unlike many LLVM headers, this one has no visible include guard in the snippet, so its correctness depends on surrounding project conventions or omitted file context.
