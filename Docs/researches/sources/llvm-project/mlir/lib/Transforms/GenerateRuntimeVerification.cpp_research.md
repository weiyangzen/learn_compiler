# Research: sources/llvm-project/mlir/lib/Transforms/GenerateRuntimeVerification.cpp

## Purpose
This file implements the `generate-runtime-verification` pass. It asks operations implementing `RuntimeVerifiableOpInterface` to generate runtime checks before those operations.

## Important APIs/data structures
`GenerateRuntimeVerificationPass` derives from generated pass base. `DefaultErrMsgGenerator` formats runtime verification failure messages with verbosity level 0 or 1 and uses `AsmState` for efficient operation printing.

## Control Flow
The pass rejects `verboseLevel` values outside `[0, 1]`. It first gathers all `RuntimeVerifiableOpInterface` operations to avoid recursively verifying operations created during generation. It creates compact printing flags, an `AsmState`, and a default error-message generator. For each gathered operation, it sets insertion before the operation and calls `generateRuntimeVerification(builder, loc, defaultErrMsgGenerator)`.

## Dependencies
It depends on MLIR builders, operation/assembly state, pass infrastructure, generated pass declarations, and `RuntimeVerifiableOpInterface`.

## Integration Points
Any operation implementing `RuntimeVerifiableOpInterface` can participate by generating verification IR through the provided builder and message callback. The pass is included in `MLIRTransforms`.

## Risks
Generated checks are inserted before each original operation, so interface implementations must avoid invalidating later insertion points in unexpected ways. Verbose level 1 prints operation text with regions skipped and large elements elided, so messages are diagnostic aids rather than full reproductions.

## Test/build signals
Tests should cover invalid verbose levels, operations that generate checks, prevention of recursive generation on newly inserted verification ops, and message text at both verbosity levels. Build requires the runtime-verifiable interface library.
