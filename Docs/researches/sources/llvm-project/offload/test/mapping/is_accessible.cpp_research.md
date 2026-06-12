# Research: sources/llvm-project/offload/test/mapping/is_accessible.cpp

## Purpose
This file validates OpenMP target mapping/runtime behavior in `sources/llvm-project/offload/test/mapping/is_accessible.cpp`. It exercises 1 OpenMP directive(s), with the main surface around `#pragma omp target teams distribute parallel for`. The executable entry/control helpers include `main`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `assert`, `omp_target_is_accessible`, `printf`
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp target teams distribute parallel for`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Device-side work is parallelized with teams/distribute/parallel-for constructs, making mapping correctness observable across many elements.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<assert.h>`, `<iostream>`, `<omp.h>`, `<stdio.h>`
- Depends on OpenMP runtime declarations from `omp.h` and libomptarget device runtime behavior.
- Relies on environment-controlled APU/zero-copy execution paths such as `HSA_XNACK` or `OMPX_APU_MAPS`.
- Lit feature gating: // REQUIRES: unified_shared_memory; // XFAIL: nvptx

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Calls OpenMP target runtime APIs directly, linking source expectations to `libomp`/`libomptarget` API contracts.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.

## Risks
- The main risk is that target offload fallback, device availability, or runtime diagnostic changes can make the test pass without exercising the intended device path.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compilexx-generic` | `// RUN: env HSA_XNACK=1 %libomptarget-run-generic 2>&1 \` | `// RUN: | %fcheck-generic` | `// RUN: %libomptarget-compilexx-generic` plus 2 more
- Check expectations include: `// REQUIRES: unified_shared_memory` | `// XFAIL: nvptx` | `// CHECK: SUCCESS` | `// NO_USM: Not accessible`
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
