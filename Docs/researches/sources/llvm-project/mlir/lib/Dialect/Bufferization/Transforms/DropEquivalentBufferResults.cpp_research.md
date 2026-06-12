# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/Transforms/DropEquivalentBufferResults.cpp

## Purpose
This transform rewrites the memref calling convention after bufferization by dropping function results that are equivalent to function arguments. It targets cases where a `func.func` returns an argument, or a `memref.cast` of an argument, and then rewrites both the function signature and all direct `func.call` users so the returned value is taken from the original call operand instead.

## Important APIs/data structures
The public entry point is `mlir::bufferization::dropEquivalentBufferResults(ModuleOp, DropBufferResultsOpts)`. The pass wrapper is `DropEquivalentBufferResultsPass`. Local helpers collect return terminators with `getReturnOps`, collect each return operand position with `getReturnOpsOperandInPos`, and compare return values to block arguments through `operandsEqualFuncArgument`, which strips `memref::CastOp` chains.

The main working structures are a `DenseMap<func::FuncOp, DenseSet<func::CallOp>>` caller map, a `BitVector` of erased result indices, and a `DenseMap<int64_t, int64_t>` mapping erased result positions to argument positions.

## Control Flow
The transform first walks calls in the module and records direct calls to non-external functions, respecting `modifyPublicFunctions`. It then iterates all eligible functions, skips functions without returns, and for each result position checks whether all return ops return the same function argument modulo memref casts. Erased result positions are removed with `funcOp.eraseResults`, every `func.return` operand list is rebuilt, and each recorded call is replaced by a new call with fewer results. For erased results, uses are replaced with the corresponding call operand, inserting `memref.cast` when the old result type differs.

## Dependencies
This file depends on the Func dialect for functions/calls/returns, the MemRef dialect for cast recognition and cast insertion, and generated bufferization pass definitions from `Passes.h.inc`.

## Integration Points
It integrates with post-bufferization cleanup and calling-convention simplification. It should run after bufferization has produced memref signatures and before later canonicalization/lowering stages that benefit from fewer function results.

## Risks
The pass only understands direct `func.call` operations resolved to `func::FuncOp`; indirect calls or non-func call interfaces are out of scope. Public function mutation is gated because changing public ABI can break external users. Multi-return consistency is strict: all return ops must agree for a result to be erased.

## Test/build signals
Expected tests should cover public/private function behavior, multiple return blocks, memref.cast insertion at call sites, external function skipping, and unchanged behavior for non-equivalent returns. Build coverage comes from the bufferization transforms library and generated pass registration.
