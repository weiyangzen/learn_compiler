# Research: sources/llvm-project/offload/test/offloading/d2d_memcpy.c

## Purpose
This file validates general libomptarget offloading behavior in `sources/llvm-project/offload/test/offloading/d2d_memcpy.c`. It exercises 2 OpenMP directive(s), with the main surface around `#pragma omp target teams distribute parallel for device(src_device)`. The executable entry/control helpers include `main`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `OMP_MAX_ACTIVE_LEVELS`, `assert`, `free`, `malloc`, `omp_get_num_devices`, `omp_target_alloc`, `omp_target_free`, `omp_target_memcpy`, `printf`
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp target teams distribute parallel for device(src_device)`; `#pragma omp target teams distribute parallel for device(dst_device)`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Device-side work is parallelized with teams/distribute/parallel-for constructs, making mapping correctness observable across many elements.
- Assertions are used as hard control-flow guards for expected values or runtime status.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<assert.h>`, `<omp.h>`, `<stdio.h>`, `<stdlib.h>`
- Depends on OpenMP runtime declarations from `omp.h` and libomptarget device runtime behavior.
- Lit feature gating: // XFAIL: intelgpu

## Integration Points
- Integrates with the broader libomptarget execution path: target region launch, device RTL selection, and host fallback/diagnostic behavior.
- Calls OpenMP target runtime APIs directly, linking source expectations to `libomp`/`libomptarget` API contracts.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.
- Tests pointer/address substitution across host variables and device addresses inside `target data` or `target` regions.

## Risks
- The main risk is that target offload fallback, device availability, or runtime diagnostic changes can make the test pass without exercising the intended device path.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compile-generic && \` | `// RUN: env OMP_MAX_ACTIVE_LEVELS=2 %libomptarget-run-generic | \` | `// RUN: %fcheck-generic -allow-empty` | `// RUN: %libomptarget-compileopt-generic && \` plus 2 more
- Check expectations include: `// XFAIL: intelgpu` | `// CHECK: PASS`
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
