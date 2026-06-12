# Research: sources/llvm-project/offload/test/api/ompx_3d.c

## Purpose
Checks OpenMP extension APIs for 3D launch coordinates in C.

## Important APIs/Data Structures
- Runtime/OpenMP APIs observed: `omp_get_default_device`, `omp_get_initial_device`, `ompx_block_dim_x`, `ompx_block_id_x`, `ompx_grid_dim_x`.
- OpenMP directives include: `#pragma omp target teams distribute parallel for map(from                      \`; `#pragma omp declare variant(isGPU) match(device = {kind(gpu)})`; `#pragma omp target map(from : r)`.
- Local functions/classes of interest: `foo`, `isGPU`, `isGPUvariant`, `defaultIsGPU`, `main`.
- Included headers/inputs: `<omp.h>`, `<ompx.h>`, `<stdio.h>`.

## Control Flow
lit compiles and/or runs the file using its `RUN:` directives, then FileCheck or exit status validates behavior. Execution enters OpenMP target code, maps data or pointers, performs device-side work, and returns results to host checks. The code calls the observed OpenMP/offload APIs and compares return values, pointer mappings, copied data, or side effects against expected values. Printed diagnostics or `PASS` lines provide FileCheck-visible signals.

## Dependencies
- Direct source dependencies are the included headers or input files listed above.
- Depends on lit substitutions from the offload test configuration.

## Integration Points
- Part of the offload API lit suite and validates public OpenMP or LLVM offload extension behavior.
- Relies on `lit.cfg` and generated site configuration for target triples, features, runtime library paths, and FileCheck substitutions.

## Risks
- Small tests may pass under host fallback unless feature gates require accelerator execution.

## Test/Build Signals
- // RUN: %libomptarget-compile-run-and-check-generic
- // CHECK: tid: 2, bid: 1, bdim: 5
- // CHECK: tid: 2, bid: 0, bdim: 1
