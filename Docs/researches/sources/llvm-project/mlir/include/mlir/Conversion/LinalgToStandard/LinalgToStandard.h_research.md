# Research: sources/llvm-project/mlir/include/mlir/Conversion/LinalgToStandard/LinalgToStandard.h

## Purpose
Utils to convert from the linalg dialect. It declares public conversion pass, pattern population, type conversion, or helper APIs for the `LinalgToStandard` conversion component.

## Important APIs/Data Structures
- Includes: `mlir/Dialect/Linalg/IR/Linalg.h`, `mlir/Pass/Pass.h`, `mlir/Transforms/DialectConversion.h`, `mlir/Conversion/Passes.h.inc`.
- Classes/structs: `ModuleOp`, `OperationPass`, `LinalgOpToLibraryCallRewrite`.
- Enums and typedef-style aliases: `OpInterfaceRewritePattern`.
- Functions and generated declarations: `populateLinalgToStandardConversionPatterns`, `MLIR_CONVERSION_LINALGTOSTANDARD_LINALGTOSTANDARD_H_`, `GEN_PASS_DECL_CONVERTLINALGTOSTANDARDPASS`.

## Control Flow
Conversion flow starts when a pass or driver constructs a conversion target/type converter, calls the declared population helpers, and lets dialect conversion apply the generated rewrite patterns. This header contributes declarations such as `populateLinalgToStandardConversionPatterns`, `ModuleOp`, `OperationPass`, `LinalgOpToLibraryCallRewrite` to that pipeline.

## Dependencies
It depends on headers `mlir/Dialect/Linalg/IR/Linalg.h`, `mlir/Pass/Pass.h`, `mlir/Transforms/DialectConversion.h`, `mlir/Conversion/Passes.h.inc`; namespace use centers on `mlir`, `linalg`.

## Integration Points
Integrated by MLIR conversion pass registration, `LinalgToStandard` library builds, and downstream tools that populate rewrite patterns or create conversion passes.

## Risks
- generated pass declarations must stay synchronized with TableGen pass records
- conversion helper signatures affect many rewrite patterns and legalization paths

## Test/Build Signals
- header guard `MLIR_CONVERSION_LINALGTOSTANDARD_LINALGTOSTANDARD_H_` protects repeated inclusion
- successful build requires generated `Passes.h.inc` declarations to exist
- APIs expose success/failure results for negative-path tests
- dialect conversion tests should verify pass registration and pattern legality
