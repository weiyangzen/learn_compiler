# Research: sources/llvm-project/mlir/lib/Conversion/ReconcileUnrealizedCasts/CMakeLists.txt

## Purpose
Defines the `MLIRReconcileUnrealizedCasts` conversion library target for the pass that removes redundant `unrealized_conversion_cast` chains.

## Important APIs/data structures
The CMake target uses `add_mlir_conversion_library` with `ReconcileUnrealizedCasts.cpp`, generated pass definitions, LLVM `Core`, and public dependencies on `MLIRIR` and `MLIRTransforms`.

## Control Flow
The build target compiles the pass implementation and makes it linkable from conversion pipelines that need cleanup after dialect conversion.

## Dependencies
Depends on `MLIRConversionPassIncGen`, `MLIRIR`, and `MLIRTransforms`.

## Integration Points
This target backs the generated `ReconcileUnrealizedCastsPass` entry point and the transform utility `reconcileUnrealizedCasts` used by the implementation.

## Risks
The library is small, but missing `MLIRTransforms` would remove the helper used to reconcile casts. Consumers generally expect this cleanup pass to be available after partial conversions.

## Test/build signals
Build success confirms the pass target and generated include wiring. Tests should run conversion pipelines that leave cyclic or no-op unrealized casts and verify cleanup when this library is linked.
