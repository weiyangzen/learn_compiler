# Research: sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVCallLowering.h

Source group: `group-006559-b66424a27b05`
Grouped report: `Docs/researches/groups/group-006559-b66424a27b05_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVCallLowering.h`
- Purpose: declaration of the RISC-V `CallLowering` subclass used by GlobalISel.
- Important symbols:
  - `RISCVCallLowering(const RISCVTargetLowering &TLI)`.
  - Overrides for `lowerReturn`, `canLowerReturn`, `lowerFormalArguments`, `lowerCall`.
  - Private helper `saveVarArgRegisters`.
- Integration role:
  - Declares the target-specific ABI lowering surface consumed by the RISCV GlobalISel selector/legalizer pipeline.
- Risks/study notes:
  - Thin header; the notable detail is scope: only vararg save logic is private, everything else is standard `CallLowering` override surface.
  - Parameter typo `MIRBuiler` in declaration is cosmetic only in this visible code.
