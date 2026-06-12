# Research: sources/llvm-project/offload/test/api/omp_indirect_func_array.c

## Purpose
Checks arrays of indirect target functions.

## Important APIs/Data Structures
- OpenMP directives include: `#pragma omp declare target indirect`; `#pragma omp end declare target`; `#pragma omp target map(local_fptr_array, local_fptr_array[0 : 3])              \`; `#pragma omp target map(val, val.fptrs[0 : 3]) map(from : results)`.
- Local functions/classes of interest: `func_a`, `func_b`, `func_c`, `func_d`, `func_e`, `func_f`, `test_array_explicit_mapping`, `test_struct_containing_array`, `main`.
- Included headers/inputs: `<assert.h>`, `<stdio.h>`.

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
- // RUN: %libomptarget-compile-run-and-check-generic
- // REQUIRES: gpu
- // CHECK: PASS
