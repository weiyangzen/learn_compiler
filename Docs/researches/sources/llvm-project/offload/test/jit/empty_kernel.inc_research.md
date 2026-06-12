# Research: sources/llvm-project/offload/test/jit/empty_kernel.inc

## Purpose
Provides a reusable empty-kernel JIT test body.

## Important APIs/Data Structures
- Runtime/OpenMP APIs observed: `omp_offloading_`.
- OpenMP directives include: `#pragma omp TGT1_DIRECTIVE`; `#pragma omp LOOP_DIRECTIVE`; `#pragma omp BODY_DIRECTIVE`; `#pragma omp TGT2_DIRECTIVE`.
- Local functions/classes of interest: `main`.

## Control Flow
The code calls the observed OpenMP/offload APIs and compares return values, pointer mappings, copied data, or side effects against expected values.

## Dependencies
- No additional listed source dependency is required; runtime behavior comes from the OpenMP/offload toolchain.

## Integration Points
- Part of JIT/offload image-loading coverage.
- Relies on `lit.cfg` and generated site configuration for target triples, features, runtime library paths, and FileCheck substitutions.

## Risks
- Small tests may pass under host fallback unless feature gates require accelerator execution.

## Test/Build Signals
- No direct `RUN:`/`CHECK:` lines are present; validation occurs when another listed test includes or consumes this file.
