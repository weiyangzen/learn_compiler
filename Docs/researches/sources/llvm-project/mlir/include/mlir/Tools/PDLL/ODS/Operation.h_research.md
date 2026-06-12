# Research: sources/llvm-project/mlir/include/mlir/Tools/PDLL/ODS/Operation.h

## Purpose

`Operation.h` declares the ODS operation model used by PDLL. It captures operation names, documentation, native class names, operands, results, attributes, variable-length status, constraints, and source location.

## Important APIs and Data Structures

- `VariableLengthKind` distinguishes `Single`, `Optional`, and `Variadic`.
- `Attribute` stores name, optional flag, and `AttributeConstraint`.
- `OperandOrResult` stores name, variable-length kind, and `TypeConstraint`.
- `Operation` stores name, summary, description, native class name, type-inference support, location, and vectors of operands/results/attributes.
- Mutators include `appendAttribute`, `appendOperand`, and `appendResult`.

## Control Flow

ODS import creates an `Operation` through `Dialect`, then appends attributes, operands, and results as record fields are parsed. PDLL semantic analysis queries the operation to validate operation expressions, member accesses, attribute names, and result/operand cardinality.

## Dependencies

The header depends on MLIR support aliases, LLVM `ArrayRef`, `SmallVector`, `StringRef`, `SMLoc`, and neighboring ODS constraint/dialect declarations.

## Integration Points

`Dialect.h` owns operation instances. `Context.h` provides top-level lookup. `AST/Types.h` can embed a `const ods::Operation *` in `OperationType`, and `AST/Nodes.h` operation expressions may use this metadata.

## Risks

The header uses the spelling `Inferrence`/`Inferrence` in API names, so callers must match existing ABI/API spelling. Constraints are stored by reference; the ODS context must outlive operations. Optional and variadic semantics are central to correct PDLL argument/result validation.

## Test and Build Signals

Signals include ODS import tests for operands/results/attributes, PDLL semantic tests for variadic and optional members, operation-name completion, and generated pattern tests for operations with inferred result types.
