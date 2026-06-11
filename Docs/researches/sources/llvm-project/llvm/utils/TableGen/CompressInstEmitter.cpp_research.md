# Research: sources/llvm-project/llvm/utils/TableGen/CompressInstEmitter.cpp

Source group: `group-007280-141752f6c529`
Grouped report: `Docs/researches/groups/group-007280-141752f6c529_research.md`

## `sources/llvm-project/llvm/utils/TableGen/CompressInstEmitter.cpp`
Purpose: TableGen backend that validates `CompressPat` declarations and emits compression, uncompression, and “is compressible” helpers for MC/Machine instructions.

Important symbols/configuration:
- Main class `CompressInstEmitter`
- Internal models:
  - `OpData` for operand/immediate/register mapping
  - `ArgData` for DAG operand indices
  - `CompressPat` for validated pattern pairs and feature requirements
- Validation/build steps:
  - `validateRegister`
  - `validateTypes`
  - `addDagOperandMapping`
  - `checkDagOperandMapping`
  - `createInstOperandMapping`
  - `evaluateCompressPat`
- Emission:
  - `emitCompressInstEmitter(..., EmitterType)`
  - Generates `compressInst`, `uncompressInst`, `isCompressibleInst`
  - Generates predicate dispatch helpers for `MCOperandPredicate` and `ImmediateCode`

Dependencies:
- TableGen codegen model: `CodeGenInstruction`, `CodeGenRegisters`, `CodeGenTarget`
- LLVM ADTs: `IndexedMap`, `StringMap`, `SmallVector`
- Backend infra: `CodeGenHelpers.h`, `TableGenBackend.h`, `IfDefEmitter`
- Uses target `AsmWriter` config and requires `PassSubtarget = true`

Integration role:
- Converts declarative compressed/uncompressed instruction pairs into emitted decision code used by assemblers, printers, and compression-aware pipelines.

Risks:
- Pattern validation is strict and fatal: operand count, tied operands, register-class containment, and size ordering must all line up.
- Immediate validation is partly deferred to generated runtime predicate code, so some bad values are not rejected at TableGen parse time.
- `isCompressOnly` suppresses reverse emission for uncompression, which matters when reading generated behavior.

Study notes:
- Sorting by source or destination opcode before emission is key to producing grouped `switch` cases.
- Feature handling supports `all_of`, `any_of`, and nested `not` in `AssemblerCondDag`, then merges both pattern predicates and destination-instruction predicates.
