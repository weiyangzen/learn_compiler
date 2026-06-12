# Research: sources/llvm-project/offload/test/mapping/present/target_enter_data.c

## Purpose
This file validates `present` map modifier behavior in `sources/llvm-project/offload/test/mapping/present/target_enter_data.c`. It exercises 4 OpenMP directive(s), with the main surface around `#pragma omp target enter data map(alloc : i)`. The executable entry/control helpers include `main`.

## Important APIs/Data Structures
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp target enter data map(alloc : i)`; `#pragma omp target enter data map(present, alloc : i)`; `#pragma omp target exit data map(delete : i)`; `#pragma omp target enter data map(present, alloc : i)`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Control explicitly creates device mappings with `target enter data` before later target execution or update/exit operations.
- Mapping teardown is explicit through `target exit data`, often checking `from`, `release`, or `delete` semantics at exit.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<stdio.h>`

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.
- Exercises the runtime error/reporting path for present-table lookups and absent mappings.

## Risks
- Tests may depend on exact runtime diagnostics for absent data and on whether unified shared memory suppresses present failures.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compile-generic` | `// RUN: %libomptarget-run-fail-generic 2>&1 \` | `// RUN: | %fcheck-generic`
- Check expectations include: `// CHECK: addr=0x[[#%x,HOST_ADDR:]], size=[[#%u,SIZE:]]` | `// CHECK-NOT: omptarget` | `// CHECK: i is present` | `// CHECK: omptarget message: device mapping required by 'present' map type modifier does not exist for host address 0x{{0*}}[[#HOST_ADDR]] ([[#SIZE]] bytes)` | `// CHECK: omptarget error: Call to getTargetPointer returned null pointer ('present' map type modifier).` plus 2 more
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
