# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/incorrect-instmap-assignment.ll

## Purpose
This regression test guards against assigning imported instruction-map entries to the wrong LLVM values.

## Important APIs/Data Structures
It defines a two-field struct, an external global, and a function taking two `i32` arguments. The body exercises aggregate or value operations where importer value mapping must distinguish operands with the same type.

## Control Flow
The function is simple and focuses on translating instructions in order while preserving argument/value identity.

## Dependencies
It depends on `mlir-translate --import-llvm`, FileCheck, and the importer's internal LLVM-value-to-MLIR-value map.

## Integration Points
The instruction map is a core importer data structure used by every function body translation. This file protects downstream correctness for any instruction referencing previously imported values.

## Risks
Incorrect map assignment may produce valid MLIR that uses the wrong operand. Same-typed function arguments are particularly risky because type checking cannot catch swaps.

## Test/Build Signals
FileCheck validates the imported function signature and expected operation sequence, providing a regression signal for value-map correctness.
