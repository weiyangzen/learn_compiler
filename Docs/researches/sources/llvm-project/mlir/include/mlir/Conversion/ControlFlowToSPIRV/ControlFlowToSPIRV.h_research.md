# Research: sources/llvm-project/mlir/include/mlir/Conversion/ControlFlowToSPIRV/ControlFlowToSPIRV.h

## Purpose
CF to SPIR-V Patterns. It declares public conversion pass, pattern population, type conversion, or helper APIs for the `ControlFlowToSPIRV` conversion component.

## Important APIs/Data Structures
- Includes: none declared directly.
- Classes/structs: `RewritePatternSet`, `SPIRVTypeConverter`.
- Enums and typedef-style aliases: none declared directly.
- Functions and generated declarations: `MLIR_CONVERSION_CONTROLFLOWTOSPIRV_CONTROLFLOWTOSPIRV_H`.

## Control Flow
Conversion flow starts when a pass or driver constructs a conversion target/type converter, calls the declared population helpers, and lets dialect conversion apply the generated rewrite patterns. This header contributes declarations such as `RewritePatternSet`, `SPIRVTypeConverter` to that pipeline.

## Dependencies
It depends on headers none declared directly; namespace use centers on `mlir`, `cf`.

## Integration Points
Integrated by MLIR conversion pass registration, `ControlFlowToSPIRV` library builds, and downstream tools that populate rewrite patterns or create conversion passes.

## Risks
- conversion helper signatures affect many rewrite patterns and legalization paths

## Test/Build Signals
- header guard `MLIR_CONVERSION_CONTROLFLOWTOSPIRV_CONTROLFLOWTOSPIRV_H` protects repeated inclusion
- dialect conversion tests should verify pass registration and pattern legality
