# Research: sources/llvm-project/llvm/utils/TableGen/Common/CodeGenInstruction.h

Source group: `group-007277-6ef8f31caa08`
Grouped report: `Docs/researches/groups/group-007277-6ef8f31caa08_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenInstruction.h`

- Purpose: declares the instruction/operand metadata model used by LLVM TableGen backends.
- Important symbols:
  - `CGIOperandList::ConstraintInfo`: compact representation of `None`, `EarlyClobber`, and `Tied` operand constraints.
  - `CGIOperandList::OperandInfo`: per-logical-operand record with source `Record`, symbolic name, suboperand names, printer/encoder method names, `MIOperandNo`, `MINumOperands`, `MIOperandInfo`, and per-piece constraints.
  - `CGIOperandList`: owns `OperandList`, `SubOpAliases`, `NumDefs`, and summary flags `isPredicable`, `hasOptionalDef`, `isVariadic`; exposes lookup and flatten/unflatten helpers.
  - `CodeGenInstruction`: wraps an instruction `Record` and stores namespace, asm string, explicit/implicit operands, many codegen flags, deprecation state, inferred-chain bookkeeping, and enum assignment.
  - Convenience queries include `hasUndefFlags`, `HasOneImplicitDefWithKnownVT`, `FlattenAsmStringVariants`, `isInOperandAPointer`, `isOutOperandAPointer`, `isInOperandImmArg`, and `isVariableLengthEncoding`.
- Dependencies: LLVM ADT containers, `MachineValueType`, `Record.h`, and forward declaration of `CodeGenTarget`.
- Integration role: this header is the stable API that other TableGen components consume after instruction records are parsed; it centralizes operand addressing, constraint representation, and instruction-property access.
- Risks:
  - Many fields are public and mutable, so later passes can depend on construction order and side effects.
  - Several booleans are packed bitfields; adding new flags requires layout care but is source-level straightforward.
  - `getSubOperandNumber` linearly scans `OperandList`, so repeated use is not O(1).
- Study notes:
  - Distinguish logical operands (`OperandList` index) from flattened MI operands (`MIOperandNo + subindex`).
  - `isVariableLengthEncoding()` uses the `Inst` field shape (`DagInit`) as a structural test rather than a dedicated flag.
