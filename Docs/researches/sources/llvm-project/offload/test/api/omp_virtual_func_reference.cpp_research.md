# Research: sources/llvm-project/offload/test/api/omp_virtual_func_reference.cpp

## Purpose
Checks virtual function dispatch through references in target regions.

## Important APIs/Data Structures
- OpenMP directives include: `#pragma omp declare target`; `#pragma omp end declare target`; `#pragma omp target data map(to : ddd, cont)`; `#pragma omp target map(bbb, ddd, cont) map(from : b_ret, d_ret, c_ret)`; `#pragma omp target map(from : b_ret, d_ret, c_ret)`.
- Local functions/classes of interest: `foo`, `test_virtual_reference`, `test_virtual_reference_implicit`, `main`.
- Included headers/inputs: `<assert.h>`, `<omp.h>`, `<stdio.h>`.

## Control Flow
lit compiles and/or runs the file using its `RUN:` directives, then FileCheck or exit status validates behavior. Execution enters OpenMP target code, maps data or pointers, performs device-side work, and returns results to host checks. Assertions provide hard failure points for incorrect behavior. Printed diagnostics or `PASS` lines provide FileCheck-visible signals.

## Dependencies
- Direct source dependencies are the included headers or input files listed above.
- Depends on lit substitutions from the offload test configuration.
- Feature requirements, exclusions, or expected failures in comments determine where it runs.

## Integration Points
- Part of the offload API lit suite and validates public OpenMP or LLVM offload extension behavior.
- Relies on `lit.cfg` and generated site configuration for target triples, features, runtime library paths, and FileCheck substitutions.

## Risks
- Feature requirements can skip coverage on systems without the advertised capability.
- Function pointer or vtable behavior depends on correct device metadata, symbol mapping, and pointer translation.

## Test/Build Signals
- // RUN: %libomptarget-compilexx-run-and-check-generic
- // REQUIRES: gpu
- // CHECK: PASS
