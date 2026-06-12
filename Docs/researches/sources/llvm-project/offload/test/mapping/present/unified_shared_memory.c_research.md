# Research: sources/llvm-project/offload/test/mapping/present/unified_shared_memory.c

## Purpose
This file validates `present` map modifier behavior in `sources/llvm-project/offload/test/mapping/present/unified_shared_memory.c`. It exercises 4 OpenMP directive(s), with the main surface around `#pragma omp requires unified_shared_memory`. The executable entry/control helpers include `main`.

## Important APIs/Data Structures
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp requires unified_shared_memory`; `#pragma omp target data map(alloc : i)`; `#pragma omp target map(present, alloc : i)`; `#pragma omp target map(present, alloc : i)`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- A scoped `target data` region bounds mapping lifetime and tests how nested target regions observe those mappings.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<stdio.h>`
- Lit feature gating: // REQUIRES: unified_shared_memory

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.
- Exercises the runtime error/reporting path for present-table lookups and absent mappings.

## Risks
- Tests may depend on exact runtime diagnostics for absent data and on whether unified shared memory suppresses present failures.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compile-generic` | `// RUN: %libomptarget-run-generic 2>&1 \` | `// RUN: | %fcheck-generic`
- Check expectations include: `// REQUIRES: unified_shared_memory` | `// CHECK-NOT: omptarget` | `// CHECK: i is present` | `// CHECK-NOT: omptarget` | `// CHECK: is present`
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
