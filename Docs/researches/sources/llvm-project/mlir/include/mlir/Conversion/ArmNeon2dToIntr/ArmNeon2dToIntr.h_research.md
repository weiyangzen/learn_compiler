# Research: sources/llvm-project/mlir/include/mlir/Conversion/ArmNeon2dToIntr/ArmNeon2dToIntr.h

## Purpose
convert Arm Neon 2d ops to intrinsics. It declares public conversion pass, pattern population, type conversion, or helper APIs for the `ArmNeon2dToIntr` conversion component.

## Important APIs/Data Structures
- Includes: `memory`, `mlir/Conversion/Passes.h.inc`.
- Classes/structs: `Pass`, `RewritePatternSet`.
- Enums and typedef-style aliases: none declared directly.
- Functions and generated declarations: `populateConvertArmNeon2dToIntrPatterns`, `MLIR_CONVERSION_ARMNEON2DTOINTR_ARMNEON2DTOINTR_H_`, `GEN_PASS_DECL_CONVERTARMNEON2DTOINTRPASS`.

## Control Flow
Conversion flow starts when a pass or driver constructs a conversion target/type converter, calls the declared population helpers, and lets dialect conversion apply the generated rewrite patterns. This header contributes declarations such as `populateConvertArmNeon2dToIntrPatterns`, `Pass`, `RewritePatternSet` to that pipeline.

## Dependencies
It depends on headers `memory`, `mlir/Conversion/Passes.h.inc`; namespace use centers on `mlir`.

## Integration Points
Integrated by MLIR conversion pass registration, `ArmNeon2dToIntr` library builds, and downstream tools that populate rewrite patterns or create conversion passes.

## Risks
- generated pass declarations must stay synchronized with TableGen pass records
- conversion helper signatures affect many rewrite patterns and legalization paths

## Test/Build Signals
- header guard `MLIR_CONVERSION_ARMNEON2DTOINTR_ARMNEON2DTOINTR_H_` protects repeated inclusion
- successful build requires generated `Passes.h.inc` declarations to exist
- dialect conversion tests should verify pass registration and pattern legality
