# Research: sources/llvm-project/mlir/include/mlir/Dialect/Func/Extensions/ShardingExtensions.h

## Purpose
Declares registration of Func external models for sharding interfaces.

## Important APIs/Data Structures
The public API is `func::registerShardingInterfaceExternalModels(DialectRegistry &registry)`.

## Control Flow
Pipelines register the external models with a dialect registry; after registration, Func operations can participate in sharding-interface queries or transformations.

## Dependencies
Depends only on a forward declaration of `DialectRegistry`.

## Integration Points
Integrated by sharding-aware passes and aggregate Func extension registration.

## Risks
If omitted, sharding-aware pipelines may treat Func operations as unsupported. Incorrect external models can misrepresent function boundary sharding semantics.

## Test/Build Signals
Build signals are compilation/linkage of the extension implementation. Tests should check sharding interface availability on Func ops after registration.
