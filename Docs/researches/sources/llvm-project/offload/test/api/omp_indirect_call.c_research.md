# Research: sources/llvm-project/offload/test/api/omp_indirect_call.c

## Purpose
Checks runtime lookup and invocation of indirect target functions.

## Important APIs/Data Structures
- Runtime/OpenMP APIs observed: `omp_indirect_call_lookup`, `llvm_omp_indirect_call_lookup`, `__llvm_omp_indirect_call_lookup`.
- OpenMP directives include: `#pragma omp begin declare variant match(device = {kind(gpu)})`; `#pragma omp declare target to(__llvm_omp_indirect_call_lookup)                 \`; `#pragma omp end declare variant`; `#pragma omp begin declare variant match(device = {kind(cpu)})`; `#pragma omp begin declare target indirect`; `#pragma omp end declare target`.
- Local functions/classes of interest: `foo`, `bar`, `baz`, `main`.
- Included headers/inputs: `<assert.h>`, `<stdio.h>`.

## Control Flow
lit compiles and/or runs the file using its `RUN:` directives, then FileCheck or exit status validates behavior. Execution enters OpenMP target code, maps data or pointers, performs device-side work, and returns results to host checks. The code calls the observed OpenMP/offload APIs and compares return values, pointer mappings, copied data, or side effects against expected values. Assertions provide hard failure points for incorrect behavior. Printed diagnostics or `PASS` lines provide FileCheck-visible signals.

## Dependencies
- Direct source dependencies are the included headers or input files listed above.
- Depends on lit substitutions from the offload test configuration.

## Integration Points
- Part of the offload API lit suite and validates public OpenMP or LLVM offload extension behavior.
- Relies on `lit.cfg` and generated site configuration for target triples, features, runtime library paths, and FileCheck substitutions.

## Risks
- Function pointer or vtable behavior depends on correct device metadata, symbol mapping, and pointer translation.

## Test/Build Signals
- // RUN: %libomptarget-compile-run-and-check-generic
- // CHECK: PASS
