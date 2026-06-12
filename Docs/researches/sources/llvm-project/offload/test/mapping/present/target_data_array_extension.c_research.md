# Research: sources/llvm-project/offload/test/mapping/present/target_data_array_extension.c

## Purpose
This file validates `present` map modifier behavior in `sources/llvm-project/offload/test/mapping/present/target_data_array_extension.c`. It exercises 4 OpenMP directive(s), with the main surface around `#pragma omp target data map(alloc : arr[LARGE])`. The executable entry/control helpers include `main`.

## Important APIs/Data Structures
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp target data map(alloc : arr[LARGE])`; `#pragma omp target data map(present, tofrom : arr[SMALL])`; `#pragma omp target data map(alloc : arr[SMALL])`; `#pragma omp target data map(present, tofrom : arr[LARGE])`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- A scoped `target data` region bounds mapping lifetime and tests how nested target regions observe those mappings.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<stdio.h>`

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.
- Exercises the runtime error/reporting path for present-table lookups and absent mappings.

## Risks
- Tests may depend on exact runtime diagnostics for absent data and on whether unified shared memory suppresses present failures.
- Array-section edge cases are prone to off-by-one length, zero-length, and assumed-size lowering differences.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compile-generic \` | `// RUN: -DEXTENDS=BEFORE` | `// RUN: %libomptarget-run-fail-generic 2>&1 \` | `// RUN: | %fcheck-generic` plus 4 more
- Check expectations include: `// CHECK: addr=0x[[#%x,SMALL_ADDR:]], size=[[#%u,SMALL_BYTES:]]` | `// CHECK: addr=0x[[#%x,LARGE_ADDR:]], size=[[#%u,LARGE_BYTES:]]` | `// CHECK-NOT: omptarget` | `// CHECK: arr is present` | `// CHECK: omptarget message: explicit extension not allowed: host address specified is 0x{{0*}}[[#LARGE_ADDR]] ([[#LARGE_BYTES]] bytes), but device allocation maps to host at 0x{{0*}}[[#SMALL_ADDR]] ([[#SMALL_BYTES]] bytes)` plus 4 more
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
