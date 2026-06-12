# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/Extensions/AllExtensions.cpp

## Purpose

This file provides a single registration entry point for all tensor dialect extensions present in this subset. It currently registers the tensor sharding external models.

## Important APIs/data structures

- `mlir::tensor::registerAllExtensions(DialectRegistry &registry)` is the exported registration function.
- It calls `registerShardingInterfaceExternalModels(registry)`.

## Control Flow

The function is linear: when invoked with a dialect registry, it forwards the registry to the sharding extension registration helper. There is no conditional registration or local state.

## Dependencies

The file includes `AllExtensions.h` and `ShardingExtensions.h`, and uses `mlir::DialectRegistry`. Its implementation depends on the sharding extension function being declared and linked.

## Integration Points

Tools or libraries that want all tensor extensions can call this one function instead of registering each extension individually. The `MLIRTensorAllExtensions` CMake target links against `MLIRTensorShardingExtensions`, matching this dependency.

## Risks

As more tensor extensions are added, this file must be updated to keep "all extensions" semantically complete. Missing a registration here would affect users that rely on the aggregate entry point.

## Test/build signals

Successful linking of `MLIRTensorAllExtensions` confirms that the sharding extension symbol is available. Runtime registration tests should verify that calling `registerAllExtensions` attaches the sharding interface models expected by the sharding extension.
