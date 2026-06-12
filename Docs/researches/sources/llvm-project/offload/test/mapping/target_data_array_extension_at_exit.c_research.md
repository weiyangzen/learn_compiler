# Research: sources/llvm-project/offload/test/mapping/target_data_array_extension_at_exit.c

## Purpose
This file validates `present` map modifier behavior in `sources/llvm-project/offload/test/mapping/target_data_array_extension_at_exit.c`. It exercises 8 OpenMP directive(s), with the main surface around `#pragma omp target data map(tofrom : arr[LARGE])`. The executable entry/control helpers include `check_is_present, check_not_present, main`.

## Important APIs/Data Structures
- Functions/control helpers defined here: `check_is_present`, `check_not_present`, `main`
- OpenMP directives/clauses under test include `#pragma omp target data map(tofrom : arr[LARGE])`; `#pragma omp target exit data map(delete : arr[LARGE])`; `#pragma omp target enter data map(alloc : arr[SMALL])`; `#pragma omp target map(alloc : arr[SMALL])`; `#pragma omp target data map(tofrom : arr[SMALL])` and 3 additional directive(s).

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Control explicitly creates device mappings with `target enter data` before later target execution or update/exit operations.
- A scoped `target data` region bounds mapping lifetime and tests how nested target regions observe those mappings.
- Mapping teardown is explicit through `target exit data`, often checking `from`, `release`, or `delete` semantics at exit.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<stdio.h>`

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Exercises the runtime error/reporting path for present-table lookups and absent mappings.

## Risks
- Array-section edge cases are prone to off-by-one length, zero-length, and assumed-size lowering differences.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compile-generic \` | `// RUN: -DEXTENDS=BEFORE` | `// RUN: %libomptarget-run-generic 2>&1 \` | `// RUN: | %fcheck-generic` plus 4 more
- Check expectations include: `// CHECK-LABEL: checking not present` | `// CHECK-NOT: omptarget` | `// CHECK-NOT: error` | `// CHECK-LABEL: checking is present` | `// CHECK-NOT: omptarget` plus 1 more
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
