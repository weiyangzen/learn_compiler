# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tosa/IR/ShardingInterfaceImpl.h

## Purpose
This header declares registration for TOSA external models of sharding interfaces.

## Important APIs and Data Structures
The public API is `void registerShardingInterfaceExternalModels(DialectRegistry &registry)`. It registers external sharding interface models for TOSA operations.

## Control Flow
Clients call the registration function during dialect registry setup. Sharding-aware passes later query TOSA operations through the registered interfaces to reason about distributed or partitioned execution.

## Dependencies
The header forward-declares `mlir::DialectRegistry` and lives in `mlir::tosa`. The implementation must depend on the concrete sharding interface and TOSA op definitions.

## Integration Points
This file connects TOSA IR to generic MLIR sharding infrastructure without requiring the core TOSA op declarations to own those models directly.

## Risks
Missing registration leaves TOSA ops opaque to sharding passes. Since the header has only a declaration, include users can compile while runtime behavior is still absent if the implementation library is not linked or registered.

## Test and Build Signals
Build signals include successful linkage of the external model implementation. Test signals should include sharding interface queries or sharding passes over representative TOSA ops.
