# Research: sources/llvm-project/offload/test/api/omp_indirect_func_struct.c

## Purpose
Checks indirect function pointers embedded in structures.

## Important APIs/Data Structures
- OpenMP directives include: `#pragma omp declare target indirect`; `#pragma omp end declare target`; `#pragma omp declare mapper(indirect_stru_mapped s)                             \`; `#pragma omp target map(global_nested_val, global_nested_val.inner.indirect0,   \`; `#pragma omp target map(global_indirect_val, global_indirect_val.indirect1,     \`; `#pragma omp target map(global_indirect_val, global_indirect_val.indirect0,     \`.
- Local functions/classes of interest: `direct_arg`, `indirect_base_arg`, `direct`, `indirect_base`, `test_nested_struct`, `test_global_struct_explicit_mapping`, `test_local_struct_explicit_mapping`, `test_global_struct_user_mapper`, `test_local_struct_user_mapper`, `main`.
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
- // RUN: %libomptarget-compile-run-and-check-generic
- // REQUIRES: gpu
- // CHECK: PASS
