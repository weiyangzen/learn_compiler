# Research: sources/llvm-project/offload/test/offloading/fortran/basic_array.c

## Purpose
This file validates general libomptarget offloading behavior in `sources/llvm-project/offload/test/offloading/fortran/basic_array.c`. It exercises 3 OpenMP directive(s), with the main surface around `#pragma omp declare target`. The executable entry/control helpers include `increment_array, increment_at, main`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `printf`
- Functions/control helpers defined here: `increment_array`, `increment_at`, `main`
- OpenMP directives/clauses under test include `#pragma omp declare target`; `#pragma omp end declare target`; `#pragma omp target map(tofrom : b [0:n])`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.
- Directive order in source is significant: `#pragma omp declare target` -> `#pragma omp end declare target` -> `#pragma omp target map(tofrom : b [0:n])`

## Dependencies
- Includes: `<stdio.h>`
- Lit feature gating: // REQUIRES: flang, amdgcn-amd-amdhsa

## Integration Points
- Integrates with the broader libomptarget execution path: target region launch, device RTL selection, and host fallback/diagnostic behavior.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.

## Risks
- The main risk is that target offload fallback, device availability, or runtime diagnostic changes can make the test pass without exercising the intended device path.

## Test/Build Signals
- Lit RUN lines: `// RUN: %flang -c -fopenmp -fopenmp-targets=amdgcn-amd-amdhsa \` | `// RUN: %S/../../Inputs/basic_array.f90 -o basic_array.o` | `// RUN: %libomptarget-compile-generic basic_array.o` | `// RUN: %t | %fcheck-generic`
- Check expectations include: `// REQUIRES: flang, amdgcn-amd-amdhsa` | `// CHECK: 0 = 1` | `// CHECK-NEXT: 1 = 2` | `// CHECK-NEXT: 2 = 3` | `// CHECK-NEXT: 3 = 4` plus 6 more
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
