# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACCMPCommon/Interfaces/OpenACCMPOpsInterfaces.h

## Purpose

`OpenACCMPOpsInterfaces.h` declares common OpenACC/OpenMP operation interfaces by including the generated interface header. It currently provides the C++ entry point for shared recipe-style operation interfaces.

## Important APIs and Data Structures

- The generated include `mlir/Dialect/OpenACCMPCommon/Interfaces/OpenACCMPOpsInterfaces.h.inc` supplies the interface declarations.
- The corresponding `.td` defines `RecipeInterface` in namespace `mlir::accomp`.
- `mlir/IR/OpDefinition.h` provides the operation/interface base definitions required by the generated code.

## Control Flow

There is no runtime control flow in this wrapper. Compilation includes operation-definition infrastructure and then imports generated interface declarations. Dialect operations use the generated interface classes through this stable header path.

## Dependencies

The header depends on MLIR operation-definition support and on the generated `.inc` file produced from `OpenACCMPOpsInterfaces.td`.

## Integration Points

OpenACC and OpenMP dialect headers include this shared wrapper when they need common interface declarations. Recipe operations can then be queried through `RecipeInterface` by generic passes that do not want to depend on dialect-specific operation classes.

## Risks

The header's correctness depends on generated include availability. Missing includes for future generated default implementations would surface as downstream compile failures, so adding richer interface methods may require updating this wrapper.

## Test and Build Signals

Build signals include successful TableGen generation and compilation of clients that include this header. Functional signals come indirectly from passes or verifiers that call common recipe interface methods.
