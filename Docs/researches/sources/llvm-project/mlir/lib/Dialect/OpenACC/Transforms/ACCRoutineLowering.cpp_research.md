# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Transforms/ACCRoutineLowering.cpp

## Purpose
Creates staged device function copies for `acc.routine` directives by wrapping cloned host bodies in `acc.compute_region` with routine parallelism metadata.

## Important APIs/data structures
Important helpers are `computeParLevel`, `getReturnValues`, `createFunctionForDeviceStaging`, `buildRoutineBody`, and `finalizeRoutines`. The pass uses `RoutineOp`, `ParLevel`, `DefaultACCToGPUMappingPolicy`, `ParWidthOp`, `buildComputeRegion`, `SpecializedRoutineAttr`, `func::FuncOp`, and `SymbolTable`.

## Control Flow
The pass skips modules without routines. For each non-bind routine with a non-external function, it computes the parallel level, creates a function copy with the same signature and a specialized-routine attribute, clones the host function body into an `acc.compute_region`, returns compute-region results, inserts the device function into the symbol table, and records the pair. Finalization points the routine op at the device function, moves the routine before it, and for `nohost` replaces host symbol uses and erases the host function.

## Dependencies
Depends on Func, OpenACC dialect, OpenACC parallel mapping, OpenACC codegen utilities, symbol tables, and IR mapping.

## Integration Points
Runs before `ACCRoutineToGPUFunc`, which moves the staged device functions to a GPU module. It also tags functions so later symbol legality checks recognize specialized routines.

## Risks
Only the first `func.return` values are collected, so unusual multi-return-control functions require careful handling through `buildComputeRegion`. Symbol replacement for `nohost` can fail. Bind routines are skipped here and handled later by erasure in the GPU movement pass.

## Test/build signals
Tests should cover seq/vector/worker/gang/gang-dim routines, bind-name skip, external skip, nohost replacement, return values, multi-block bodies wrapped through codegen utilities, and missing function diagnostics.
