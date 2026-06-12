# Research: sources/llvm-project/offload/test/Inputs/declare_indirect_func.c

## Purpose
Defines a minimal `declare target indirect` function input for tests that need an external indirect target function declaration.

## Important APIs/Data Structures
- OpenMP directives include: `#pragma omp declare target indirect to(func)`.
- Local functions/classes of interest: `func`.

## Control Flow
Execution enters OpenMP target code, maps data or pointers, performs device-side work, and returns results to host checks.

## Dependencies
- No additional listed source dependency is required; runtime behavior comes from the OpenMP/offload toolchain.

## Integration Points
- Input helper for another lit test or compile pipeline.
- Relies on `lit.cfg` and generated site configuration for target triples, features, runtime library paths, and FileCheck substitutions.

## Risks
- Function pointer or vtable behavior depends on correct device metadata, symbol mapping, and pointer translation.

## Test/Build Signals
- No direct `RUN:`/`CHECK:` lines are present; validation occurs when another listed test includes or consumes this file.
