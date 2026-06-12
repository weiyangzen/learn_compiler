# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tensor/Transforms/RuntimeOpVerification.h

## Purpose
This header declares registration of Tensor dialect external models for runtime-verifiable operation interfaces.

## Important APIs and Data Structures
The public API is `void registerRuntimeVerifiableOpInterfaceExternalModels(DialectRegistry &registry)`. It registers external interface models on a dialect registry.

## Control Flow
Clients register the models during MLIR context setup. Passes that generate runtime verification code query Tensor ops through the interface and use the registered models to emit checks.

## Dependencies
The header forward-declares `DialectRegistry` and does not include Tensor operation definitions. The implementation library must provide the interface models and link to Tensor and runtime verification infrastructure.

## Integration Points
This file integrates Tensor ops with runtime shape/value verification passes. It is relevant for dynamic Tensor IR where compile-time verification cannot prove all constraints.

## Risks
Missing external model registration can leave Tensor operations without expected runtime checks. Overly weak or overly strict models can either miss dynamic errors or reject/guard valid IR unnecessarily.

## Test and Build Signals
Build signals include successful linkage of the runtime verification model library. Test signals should inspect generated runtime checks for Tensor ops with dynamic ranks, dimensions, or subset parameters.
