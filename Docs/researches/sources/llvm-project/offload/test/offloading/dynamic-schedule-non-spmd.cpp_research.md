# Research: sources/llvm-project/offload/test/offloading/dynamic-schedule-non-spmd.cpp

## Purpose
This file validates general libomptarget offloading behavior, dynamic offload module loading or scheduling behavior in `sources/llvm-project/offload/test/offloading/dynamic-schedule-non-spmd.cpp`. It exercises 2 OpenMP directive(s), with the main surface around `#pragma omp target map(tofrom : result[ : N])`. The executable entry/control helpers include `main, schedule`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `printf`
- Functions/control helpers defined here: `main`, `schedule`
- OpenMP directives/clauses under test include `#pragma omp target map(tofrom : result[ : N])`; `#pragma omp parallel for schedule(dynamic, chunk)`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Device-side work is parallelized with teams/distribute/parallel-for constructs, making mapping correctness observable across many elements.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<omp.h>`, `<stdio.h>`
- Depends on OpenMP runtime declarations from `omp.h` and libomptarget device runtime behavior.
- Lit feature gating: // REQUIRES: amdgcn-amd-amdhsa; // UNSUPPORTED: aarch64-unknown-linux-gnu; // UNSUPPORTED: x86_64-unknown-linux-gnu; // UNSUPPORTED: s390x-ibm-linux-gnu

## Integration Points
- Integrates with the broader libomptarget execution path: target region launch, device RTL selection, and host fallback/diagnostic behavior.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.

## Risks
- The main risk is that target offload fallback, device availability, or runtime diagnostic changes can make the test pass without exercising the intended device path.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compilexx-generic && %libomptarget-run-generic 2>&1 | %fcheck-generic`
- Check expectations include: `// UNSUPPORTED: aarch64-unknown-linux-gnu` | `// UNSUPPORTED: x86_64-unknown-linux-gnu` | `// UNSUPPORTED: s390x-ibm-linux-gnu` | `// REQUIRES: amdgcn-amd-amdhsa` | `// CHECK: SUCCESS CHUNK SIZE 1` plus 1 more
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
