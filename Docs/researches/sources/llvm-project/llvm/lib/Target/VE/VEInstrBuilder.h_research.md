# Research: sources/llvm-project/llvm/lib/Target/VE/VEInstrBuilder.h

Source group: `group-006599-7c8a439820bd`
Grouped report: `Docs/researches/groups/group-006599-7c8a439820bd_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VEInstrBuilder.h`
Purpose: tiny helper for building frame-index-based memory operands with `BuildMI`.

Important symbols/configuration:
- `addFrameReference(const MachineInstrBuilder&, int FI, int Offset = 0, bool ThreeOp = true)`.
- Encodes VE memory operand ordering:
  - three-op form: `FrameIndex, 0, Offset`
  - two-op form: `FrameIndex, Offset`

Dependencies/integration:
- Used in frame lowering and SjLj helpers to keep frame-reference operand construction consistent.

Risks/study notes:
- The helper bakes in operand ordering assumptions from VE memory instruction forms; misuse of `ThreeOp` would silently build malformed MIR.
