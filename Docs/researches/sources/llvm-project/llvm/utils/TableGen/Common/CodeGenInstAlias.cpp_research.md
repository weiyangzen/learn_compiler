# Research: sources/llvm-project/llvm/utils/TableGen/Common/CodeGenInstAlias.cpp

Source group: `group-007276-af21de270678`
Grouped report: `Docs/researches/groups/group-007276-af21de270678_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenInstAlias.cpp`
Purpose: parses and validates `InstAlias` TableGen records into a structured `CodeGenInstAlias` form that later codegen/asm-matcher stages can consume.

Important symbols/configuration:
- `CodeGenInstAlias::ResultOperand::getMINumOperands()`: derives how many `MachineInstr` operands a result operand expands into, using `MIOperandInfo` when present.
- `matchSimpleOperand`: validates a single alias DAG argument against an instruction operand, covering register classes, register operands, `RegisterByHwMode`, concrete registers, `zero_reg`, immediates, and operand defs.
- `matchComplexOperand`: validates whole complex operands for `Operand` defs with suboperand structure.
- `CodeGenInstAlias` ctor: verifies `ResultInst` root is an `Instruction`, checks repeated named result args have consistent classes, walks instruction operands, skips certain tied operands, and builds `ResultOperands` plus `ResultInstOperandIndex`.

Dependencies/integration role:
- Integrates with `CodeGenInstruction`, `CodeGenRegisters`, and `CodeGenTarget` to validate alias result operands against real instruction operand schemas.
- Relies on TableGen `DagInit` structure and emits fatal errors on invalid alias specifications.

Risks:
- Alias parsing is strict and fatal; operand mismatches, missing names, extra args, or class incompatibilities terminate generation.
- Tied-operand skipping logic is subtle: tied single-operand registers may be omitted unless complex-operand structure forces explicit representation.
- `RegisterByHwMode` support is only partially annotated here (`TODO: Verify RegClassByHwMode usage`), indicating a potential validation gap.

Study notes:
- The constructor is effectively the entire parser/validator; reading it top-to-bottom gives the alias contract.
- `ResultInstOperandIndex` is important for later mapping from alias operands back to concrete instruction operand/suboperand positions.
