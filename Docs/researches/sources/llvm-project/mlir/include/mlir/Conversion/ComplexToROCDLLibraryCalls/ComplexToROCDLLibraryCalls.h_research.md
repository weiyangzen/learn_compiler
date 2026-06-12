# Research: sources/llvm-project/mlir/include/mlir/Conversion/ComplexToROCDLLibraryCalls/ComplexToROCDLLibraryCalls.h

## Purpose
convert from Complex to ROCDL calls. It declares public conversion pass, pattern population, type conversion, or helper APIs for the `ComplexToROCDLLibraryCalls` conversion component.

## Important APIs/Data Structures
- Includes: `mlir/IR/PatternMatch.h`, `mlir/Pass/Pass.h`, `mlir/Conversion/Passes.h.inc`.
- Classes/structs: `RewritePatternSet`.
- Enums and typedef-style aliases: none declared directly.
- Functions and generated declarations: `MLIR_CONVERSION_COMPLEXTOROCDLLIBRARYCALLS_COMPLEXTOROCDLLIBRARYCALLS_H_`, `GEN_PASS_DECL_CONVERTCOMPLEXTOROCDLLIBRARYCALLS`.

## Control Flow
Conversion flow starts when a pass or driver constructs a conversion target/type converter, calls the declared population helpers, and lets dialect conversion apply the generated rewrite patterns. This header contributes declarations such as `RewritePatternSet` to that pipeline.

## Dependencies
It depends on headers `mlir/IR/PatternMatch.h`, `mlir/Pass/Pass.h`, `mlir/Conversion/Passes.h.inc`; namespace use centers on `mlir`.

## Integration Points
Integrated by MLIR conversion pass registration, `ComplexToROCDLLibraryCalls` library builds, and downstream tools that populate rewrite patterns or create conversion passes.

## Risks
- generated pass declarations must stay synchronized with TableGen pass records
- conversion helper signatures affect many rewrite patterns and legalization paths

## Test/Build Signals
- header guard `MLIR_CONVERSION_COMPLEXTOROCDLLIBRARYCALLS_COMPLEXTOROCDLLIBRARYCALLS_H_` protects repeated inclusion
- successful build requires generated `Passes.h.inc` declarations to exist
- dialect conversion tests should verify pass registration and pattern legality
