# Research: sources/llvm-project/mlir/lib/Dialect/Func/Extensions/ShardingExtensions.cpp

## Purpose
This file registers sharding interface external models for Func dialect operations.

## Important APIs/data structures
The public API is `mlir::func::registerShardingInterfaceExternalModels`. It attaches `shard::IndependentParallelIteratorDomainShardingInterface<ReturnOp>` to `func::ReturnOp`.

## Control flow
The registry extension runs when `FuncDialect` is available and attaches the sharding interface model to `ReturnOp`.

## Dependencies
The file depends on Func ops, Shard sharding interface implementation helpers, and `MLIRContext`.

## Integration points
Sharding-aware passes can use the attached interface on `func.return` after this extension is registered, allowing return operations to participate in independent parallel iterator domain sharding analysis.

## Risks
Only `ReturnOp` is covered here. Pipelines that forget to register this extension will not see the external sharding model. The template model behavior is defined outside this file, so changes in the sharding interface implementation affect Func return semantics.

## Test/build signals
The file builds into `MLIRFuncShardingExtensions`. Tests should verify interface availability on `func.return` when the extension is registered.
