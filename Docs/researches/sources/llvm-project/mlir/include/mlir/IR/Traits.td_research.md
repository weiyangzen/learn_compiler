# Research: sources/llvm-project/mlir/include/mlir/IR/Traits.td

## Purpose
Provides the TableGen base classes used to model traits for MLIR entities such as operations, attributes, and types.

## Important APIs and Data Structures
`Trait` is the root marker. `TraitList` aggregates multiple traits. `NativeTrait` names a C++ trait and can inject extra declaration/definition snippets. `ParamNativeTrait` forms template-parameterized native trait names. `GenInternalTrait` represents generator-only traits. `PredTrait` binds a human-readable summary to a predicate.

## Control Flow
This file is declarative; consumers compose trait records in ODS definitions. Later TableGen backends interpret the records to emit C++ trait inheritance, verification hooks, generated methods, or generator-specific behavior.

## Dependencies
Depends on TableGen primitives and `Pred` definitions available from the broader ODS include stack. It does not include C++ headers directly.

## Integration Points
All dialect ODS files use these trait abstractions through `OpBase.td` and related TableGen includes. Interface and op definitions attach traits to shape generated APIs and verification.

## Risks
`NativeTrait` strings must match real C++ trait names. `ParamNativeTrait` emits names in the nested `TraitName<Parameters>::Impl` form, so malformed parameters surface as generated C++ compile failures. Generator-only traits can affect emitted code without a visible runtime trait.

## Test and Build Signals
Build failures in generated op/interface code are the main signal. Focused TableGen tests should cover trait lists, native traits with extra declarations, parameterized traits, and predicate-based trait verification.
