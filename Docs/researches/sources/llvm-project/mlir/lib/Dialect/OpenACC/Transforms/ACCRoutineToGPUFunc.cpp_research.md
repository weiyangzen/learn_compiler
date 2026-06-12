# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Transforms/ACCRoutineToGPUFunc.cpp

## Purpose
Moves materialized OpenACC routine functions into a GPU module as `gpu.func` operations so device code can call them.

## Important APIs/data structures
The pass `ACCRoutineToGPUFunc` uses `createGPUFuncFromFunc`, `collectRoutineCandidates`, `processCallsInRoutines`, `cloneFuncsToGPUModule`, `cleanupHostModule`, `CloneCandidate`, `RoutineOp`, `gpu::GPUModuleOp`, `gpu::GPUFuncOp`, `CallOpInterface`, `SymbolTable`, and `OpenACCSupport`.

## Control Flow
The pass obtains or creates the GPU module, collects non-bind routines as clone candidates and bind routines for erasure, emits routine-generation remarks, walks routine callees to add valid non-routine callees to the clone set, clones functions as GPU functions or declarations, rewrites `func.return` to `gpu.return`, preserves specialized-routine attributes, renames specialized device functions back to original routine names, erases host specialized/nohost copies, and deletes bind-name routine ops.

## Dependencies
Depends on Func and GPU dialects, OpenACC analysis/support, call interfaces, symbol tables, and LLVM set vectors.

## Integration Points
Requires `ACCRoutineLowering` for non-seq materialized routines. It coordinates with `OpenACCSupport::isValidSymbolUse` to decide whether extra callees may appear in device code.

## Risks
`llvm::zip` is used over candidate function names and materialized routine sets, so set ordering must remain consistent with insertion. Call processing only walks the initial routine bodies and does not recursively expand arbitrary valid callees. Cloning declarations leaves them as `func.func` clones inserted into a GPU symbol table, which depends on downstream expectations.

## Test/build signals
Tests should cover full-body GPU function cloning, declaration cloning, return conversion, specialized-routine rename, nohost cleanup, bind erasure, valid runtime/intrinsic callees, unsupported call diagnostics, and pre-existing GPU module reuse.
