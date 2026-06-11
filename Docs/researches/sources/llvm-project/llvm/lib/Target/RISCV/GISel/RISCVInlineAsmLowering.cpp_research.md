# Research: sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVInlineAsmLowering.cpp

Source group: `group-006559-b66424a27b05`
Grouped report: `Docs/researches/groups/group-006559-b66424a27b05_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVInlineAsmLowering.cpp`
- Purpose: lowers LLVM IR inline-asm operands under GlobalISel for RISC-V-specific constraints.
- Important behavior:
  - Rejects multi-character constraints immediately.
  - Handles target-specific one-letter constraints:
    - `I`: signed 12-bit immediate.
    - `J`: integer zero.
    - `K`: unsigned 5-bit immediate.
    - `S`: alias forwarded to generic `"s"` handling.
  - Falls back to `InlineAsmLowering::lowerAsmOperandForConstraint` for target-independent constraints.
- Dependencies:
  - Uses `ConstantInt`, `MachineOperand`, `MachineIRBuilder`, and `MathExtras` predicates like `isInt<12>` / `isUInt<5>`.
- Integration role:
  - Provides the RISC-V side of INLINEASM operand materialization in the GISel pipeline, complementing parser-side asm constraint semantics.
- Risks/study notes:
  - Constraint support is intentionally small; any unsupported RISC-V constraint must be handled elsewhere or will fail lowering.
  - Semantics are value-based only here; no visible register-constraint custom lowering in this file.
