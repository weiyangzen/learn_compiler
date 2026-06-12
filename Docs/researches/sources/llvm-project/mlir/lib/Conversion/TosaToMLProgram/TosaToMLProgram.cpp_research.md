# Research: sources/llvm-project/mlir/lib/Conversion/TosaToMLProgram/TosaToMLProgram.cpp

## Purpose
This file contains rewrite patterns that lower TOSA variable operations into MLProgram global storage operations.

## Important APIs/data structures
Pattern classes are `VariableOpConverter`, `VariableWriteOpConverter`, and `VariableReadOpConverter`. The exported population API is `mlir::tosa::populateTosaToMLProgramConversionPatterns`. It uses `tosa::getVariableType`, `ml_program::GlobalOp`, `ml_program::GlobalStoreOp`, `ml_program::GlobalLoadOp`, and `SymbolRefAttr`.

## Control Flow
`VariableOpConverter` creates a mutable private `ml_program.global` with the same name, inferred variable type, and initial value. `VariableWriteOpConverter` creates an `ml_program.global_store` to a symbol reference derived from the TOSA name. `VariableReadOpConverter` creates an `ml_program.global_load` with the original result type. The population function installs all three patterns.

## Dependencies
The file depends on the TOSA-to-MLProgram conversion header, MLProgram IR, TOSA IR, and pattern rewriting.

## Integration Points
`TosaToMLProgramPass.cpp` marks TOSA variable operations illegal and uses this file's pattern population API. The resulting globals integrate with MLProgram symbol semantics and later MLProgram lowering or interpretation.

## Risks
The conversion assumes TOSA variable names map cleanly to MLProgram symbol references. Visibility is set to private for globals, which is appropriate for module-local variables but could matter if external symbol expectations change.

## Test/build signals
Tests should verify initial value preservation, mutable private global creation, read/write symbol references, and multiple variable names without collisions.
