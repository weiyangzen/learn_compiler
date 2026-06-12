# Research: sources/llvm-project/offload/test/libc/global_ctor_dtor.cpp

## Purpose
Checks device-side global constructor and destructor execution.

## Important APIs/Data Structures
- OpenMP directives include: `#pragma omp begin declare target device_type(nohost)`; `#pragma omp end declare target`; `#pragma omp target`.
- Local functions/classes of interest: `main`.
- Included headers/inputs: `<stdio.h>`.

## Control Flow
lit compiles and/or runs the file using its `RUN:` directives, then FileCheck or exit status validates behavior. Execution enters OpenMP target code, maps data or pointers, performs device-side work, and returns results to host checks. Printed diagnostics or `PASS` lines provide FileCheck-visible signals.

## Dependencies
- Direct source dependencies are the included headers or input files listed above.
- Depends on lit substitutions from the offload test configuration.
- Feature requirements, exclusions, or expected failures in comments determine where it runs.

## Integration Points
- Part of device libc/RPC coverage.
- Relies on `lit.cfg` and generated site configuration for target triples, features, runtime library paths, and FileCheck substitutions.

## Risks
- Feature requirements can skip coverage on systems without the advertised capability.
- Device libc behavior depends on RPC/server support and output ordering by backend.

## Test/Build Signals
- // RUN: %libomptarget-compilexx-run-and-check-generic
- // REQUIRES: libc
- // CHECK: void ctor1()
- // CHECK: void ctor2()
- // CHECK: void ctor3()
- // CHECK: S::S()
- // CHECK: S::~S()
- // CHECK: void dtor3()
- // CHECK: void dtor2()
- // CHECK: void dtor1()
