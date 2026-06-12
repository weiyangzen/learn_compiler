# Research: sources/llvm-project/mlir/lib/Dialect/Func/Extensions/AllExtensions.cpp

## Purpose
This file provides a single registration entry point for all Func dialect extensions implemented in this directory.

## Important APIs/data structures
The public API is `mlir::func::registerAllExtensions(DialectRegistry &)`.

## Control flow
`registerAllExtensions` calls `registerInlinerExtension` and `registerShardingInterfaceExternalModels` on the supplied registry.

## Dependencies
The file depends on the Func all-extensions header and the individual inliner and sharding extension headers.

## Integration points
Tools can call this one function to install all current Func extensions into a `DialectRegistry` rather than registering each extension separately.

## Risks
The aggregation must be updated when new Func extensions are added. Missing an extension here means users of the all-extensions helper will not see it.

## Test/build signals
The file builds into `MLIRFuncAllExtensions`. Tests or tools that rely on both inliner and sharding extensions through the aggregate registration validate this integration.
