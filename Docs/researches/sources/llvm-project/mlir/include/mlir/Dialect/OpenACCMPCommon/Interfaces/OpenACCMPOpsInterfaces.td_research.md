# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACCMPCommon/Interfaces/OpenACCMPOpsInterfaces.td

## Purpose

`OpenACCMPOpsInterfaces.td` defines shared operation interfaces for OpenACC/OpenMP dialect operations beyond atomic-specific behavior. At present, it defines a recipe interface used by operations that own executable regions.

## Important APIs and Data Structures

- `RecipeInterface` is an `OpInterface` in namespace `mlir::accomp`.
- Its `getAllocaBlock(Region &region)` method returns the block where alloca-like operations should be inserted for a recipe region.
- The default implementation returns `&region.front()`.

## Control Flow

The file is declarative TableGen with one embedded default C++ implementation. When an operation implements `RecipeInterface` and does not override `getAllocaBlock`, callers are directed to insert allocation-like operations into the entry block of the provided region.

## Dependencies

It includes `mlir/IR/OpBase.td`. The generated C++ depends on MLIR `Region` and `Block` types through the method signature and implementation.

## Integration Points

OpenACC/OpenMP recipe operations can use this common interface to expose region allocation placement to materialization and lowering passes. The default keeps simple single-entry recipes cheap while allowing dialect-specific operations to override placement if their region structure becomes more complex.

## Risks

The default assumes the region is non-empty. Callers or operation verifiers must maintain that invariant before invoking the method. If future recipes require nested insertion points or prologue blocks, relying on the default could place allocations incorrectly.

## Test and Build Signals

Build signals are successful generation of interface `.inc` files. Test signals include recipe materialization/lowering tests that allocate into the expected block and verifier coverage for recipe region shape.
