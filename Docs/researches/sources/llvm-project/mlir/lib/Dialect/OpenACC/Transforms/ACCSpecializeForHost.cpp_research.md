# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Transforms/ACCSpecializeForHost.cpp

## Purpose
Converts OpenACC operations to host-compatible forms, either for orphan operations outside compute regions or for full host fallback paths.

## Important APIs/data structures
The file defines `ACCSpecializeForHost`, `populateACCOrphanToHostPatterns`, `populateACCHostFallbackPatterns`, orphan atomic conversion patterns, orphan loop conversion, and orphan data-entry conversion. It uses `PointerLikeType` load/store/copy hooks, `convertACCLoopToSCFFor`, `convertUnstructuredACCLoopToSCFExecuteRegion`, and shared ACC specialization patterns.

## Control Flow
The pass skips specialized ACC routines. Otherwise it chooses pattern population based on `enableHostFallback`, configures top-down greedy rewriting, and applies patterns to the function. Orphan mode rewrites atomics, orphan loops, and detached cache/private/firstprivate/reduction ops only when outside compute constructs. Host fallback mode additionally replaces all data entries with variables, erases exits/unstructured/runtime ops, unwraps data/compute/declare regions, and erases terminators.

## Dependencies
Depends on Func, OpenACC analysis/support, OpenACC loop utilities, specialization pattern helpers, builtins, and greedy rewriting.

## Integration Points
The host fallback pattern set is reused by `ACCIfClauseLowering` for the false branch of compute-construct if clauses. Orphan mode is suitable for host routine cleanup without destroying legitimate compute/data constructs.

## Risks
Atomic lowering intentionally produces non-atomic load/store behavior for host fallback/orphan contexts; this must match intended semantics. Pointer-like type hooks are mandatory for atomic memory operations. Orphan detection is structural and can miss unusual uses.

## Test/build signals
Tests should cover all four atomic forms, structured and unstructured loop conversion, orphan data entries, full fallback data/compute unwraps, runtime erasure, specialized routine skip, and unsupported pointer-like diagnostics.
