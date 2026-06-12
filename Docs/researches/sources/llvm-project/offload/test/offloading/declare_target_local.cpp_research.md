# Research: sources/llvm-project/offload/test/offloading/declare_target_local.cpp

## Purpose
This file validates general libomptarget offloading behavior in `sources/llvm-project/offload/test/offloading/declare_target_local.cpp`. It exercises 4 OpenMP directive(s), with the main surface around `#pragma omp declare target local(local_var)`. The executable entry/control helpers include `main`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `printf`
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp declare target local(local_var)`; `#pragma omp target map(from : init)`; `#pragma omp target`; `#pragma omp target map(from : persist)`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.
- Directive order in source is significant: `#pragma omp declare target local(local_var)` -> `#pragma omp target map(from : init)` -> `#pragma omp target` -> `#pragma omp target map(from : persist)`

## Dependencies
- Includes: `<cstdio>`

## Integration Points
- Integrates with the broader libomptarget execution path: target region launch, device RTL selection, and host fallback/diagnostic behavior.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.

## Risks
- The main risk is that target offload fallback, device availability, or runtime diagnostic changes can make the test pass without exercising the intended device path.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compilexx-generic -fopenmp-version=60` | `// RUN: %libomptarget-run-generic | %fcheck-generic` | `// RUN: %libomptarget-compileoptxx-generic -fopenmp-version=60` | `// RUN: %libomptarget-run-generic | %fcheck-generic`
- Check expectations include: `// CHECK: PASS`
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
