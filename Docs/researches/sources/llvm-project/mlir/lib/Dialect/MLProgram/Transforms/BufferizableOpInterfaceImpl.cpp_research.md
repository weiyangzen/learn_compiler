# Research: sources/llvm-project/mlir/lib/Dialect/MLProgram/Transforms/BufferizableOpInterfaceImpl.cpp

## Purpose
This file registers external `BufferizableOpInterface` models for selected MLProgram global operations, enabling one-shot bufferization to convert tensor-typed MLProgram globals and accesses into memref globals, `memref.get_global`, and memory copies.

## Important APIs/data structures
`ExternalModelBase` supplies default aliasing and relation behavior. `GlobalOpInterface` bufferizes `ml_program.global` to `memref.global`. `GlobalLoadOpInterface` bufferizes `ml_program.global_load` to `memref.get_global`. `GlobalStoreOpInterface` bufferizes `ml_program.global_store` to `memref.get_global` plus a configured memcpy. `registerBufferizableOpInterfaceExternalModels` attaches these models to `GlobalOp`, `GlobalLoadOp`, and `GlobalStoreOp`.

## Control Flow
Registration adds a dialect extension for `MLProgramDialect`. During bufferization, `GlobalOpInterface` requires an initial value, removes the original symbol from bufferization state, creates a memref global with static identity layout, and reinserts the replacement symbol. Loads compute a memref type from the tensor result type and replace the op with `memref.get_global`. Stores get the target global memref, obtain the source buffer for the tensor value, emit a memcpy, and erase the original store.

## Dependencies
The file depends on Bufferization IR/interfaces, bufferization transform utilities, MLProgram IR, and MemRef IR. It relies on `getMemRefTypeWithStaticIdentityLayout`, `replaceOpWithNewBufferizedOp`, `getBuffer`, and `BufferizationOptions::createMemCpy`.

## Integration Points
This is the bridge between MLProgram tensor globals and memref-based lowerings. It must be registered in dialect registries used by bufferization pipelines; otherwise MLProgram global ops remain unsupported or unbufferized.

## Risks
Only `global`, `global_load`, and `global_store` are covered; graph and const load variants are not modeled here. `GlobalOpInterface` fails if the global has no value, so mutable uninitialized tensor globals cannot bufferize through this path. The implementation assumes tensor types and static identity-layout memrefs; non-tensor globals or layout-sensitive requirements would need additional handling.

## Test/build signals
Build signals come from linking against bufferization and memref libraries. Behavioral tests should run bufferization over MLProgram globals, confirm symbol replacement, verify constant/mutable flags map to `memref.global`, and check that stores emit the expected copy sequence.
