# Research: sources/llvm-project/mlir/include/mlir/Conversion/ComplexToLibm/ComplexToLibm.h

## Purpose
Utils to convert from the complex dialect. It declares public conversion pass, pattern population, type conversion, or helper APIs for the `ComplexToLibm` conversion component.

## Important APIs/Data Structures
- Includes: `mlir/Pass/Pass.h`, `mlir/Transforms/DialectConversion.h`, `mlir/Conversion/Passes.h.inc`.
- Classes/structs: `OperationPass`.
- Enums and typedef-style aliases: none declared directly.
- Functions and generated declarations: `MLIR_CONVERSION_COMPLEXTOLIBM_COMPLEXTOLIBM_H_`, `GEN_PASS_DECL_CONVERTCOMPLEXTOLIBM`.

## Control Flow
Conversion flow starts when a pass or driver constructs a conversion target/type converter, calls the declared population helpers, and lets dialect conversion apply the generated rewrite patterns. This header contributes declarations such as `OperationPass` to that pipeline.

## Dependencies
It depends on headers `mlir/Pass/Pass.h`, `mlir/Transforms/DialectConversion.h`, `mlir/Conversion/Passes.h.inc`; namespace use centers on `mlir`.

## Integration Points
Integrated by MLIR conversion pass registration, `ComplexToLibm` library builds, and downstream tools that populate rewrite patterns or create conversion passes.

## Risks
- generated pass declarations must stay synchronized with TableGen pass records
- conversion helper signatures affect many rewrite patterns and legalization paths

## Test/Build Signals
- header guard `MLIR_CONVERSION_COMPLEXTOLIBM_COMPLEXTOLIBM_H_` protects repeated inclusion
- successful build requires generated `Passes.h.inc` declarations to exist
- dialect conversion tests should verify pass registration and pattern legality
