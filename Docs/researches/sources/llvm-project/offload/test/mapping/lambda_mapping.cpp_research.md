# Research: sources/llvm-project/offload/test/mapping/lambda_mapping.cpp

## Purpose
This file validates OpenMP target mapping/runtime behavior in `sources/llvm-project/offload/test/mapping/lambda_mapping.cpp`. It exercises 2 OpenMP directive(s), with the main surface around `#pragma omp target parallel for schedule(static)`. The executable entry/control helpers include `forall, main`.

## Important APIs/Data Structures
- Functions/control helpers defined here: `forall`, `main`
- OpenMP directives/clauses under test include `#pragma omp target parallel for schedule(static)`; `#pragma omp target data map(tofrom : C[0 : N]) map(to : A[0 : N], B[0 : N])`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- A scoped `target data` region bounds mapping lifetime and tests how nested target regions observe those mappings.
- Device-side work is parallelized with teams/distribute/parallel-for constructs, making mapping correctness observable across many elements.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<iostream>`
- Lit feature gating: // REQUIRES: libc

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.

## Risks
- The main risk is that target offload fallback, device availability, or runtime diagnostic changes can make the test pass without exercising the intended device path.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compilexx-generic` | `// RUN: env LIBOMPTARGET_HEAP_SIZE=24000000 \` | `// RUN: %libomptarget-run-generic 2>&1 | %fcheck-generic` | `// RUN: %libomptarget-compileoptxx-run-and-check-generic`
- Check expectations include: `// REQUIRES: libc` | `// CHECK: Succeeded`
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
