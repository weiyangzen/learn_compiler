# Research: sources/llvm-project/polly/include/polly/CodeGen/LoopGeneratorsKMP.h

## Purpose
Declares the LLVM OpenMP runtime (`libomp`/KMP) implementation of Polly's parallel loop generator.

## Important APIs/data structures
Defines final class `ParallelLoopGeneratorKMP : ParallelLoopGenerator`, with `SourceLocationInfo`, scheduling conversion via `getSchedType`, architecture query `is64BitArch`, and runtime-call creators for fork, thread number, thread count, dispatch init/next, static init/fini, and source-location metadata.

## Control flow
The constructor creates dummy source-location metadata. Runtime-specific methods emit KMP calls to configure threading, scheduling, dynamic/static chunk acquisition, and subfunction execution. It overrides base parallel-loop deployment and subfunction creation hooks.

## Dependencies
Depends on generic loop generator declarations, Polly IR builder, SCoP helpers, LLVM `GlobalValue`, `GlobalVariable`, values/functions, and OpenMP scheduling constants.

## Integration points
Used by Polly OpenMP code generation when targeting LLVM's OpenMP runtime rather than GNU's runtime.

## Risks
KMP API signatures differ by architecture and scheduling mode. Chunk-size conversion can change static chunked/non-chunked behavior, so option mapping must be exact.

## Test/build signals
Validated by OpenMP/KMP codegen tests, IR checks for KMP calls, and runtime execution with libomp.
