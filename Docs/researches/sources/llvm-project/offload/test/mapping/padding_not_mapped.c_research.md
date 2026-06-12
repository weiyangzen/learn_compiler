# Research: sources/llvm-project/offload/test/mapping/padding_not_mapped.c

## Purpose
This file validates `present` map modifier behavior in `sources/llvm-project/offload/test/mapping/padding_not_mapped.c`. It exercises 3 OpenMP directive(s), with the main surface around `#pragma omp target enter data map(alloc: s.y, s.z)`. The executable entry/control helpers include `main`. Local data shapes include `S`.

## Important APIs/Data Structures
- Data structures/classes declared locally: `S`
- Runtime/library APIs observed: `omp_get_default_device`, `omp_target_is_present`
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp target enter data map(alloc: s.y, s.z)`; `#pragma omp target update from(s.x) // should have no effect`; `#pragma omp target enter data map(present, alloc: s.x)`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Control explicitly creates device mappings with `target enter data` before later target execution or update/exit operations.
- Host/device synchronization is made explicit through `target update`, so stale-copy and direction bugs are visible.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<omp.h>`, `<stdio.h>`
- Depends on OpenMP runtime declarations from `omp.h` and libomptarget device runtime behavior.

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Calls OpenMP target runtime APIs directly, linking source expectations to `libomp`/`libomptarget` API contracts.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.
- Exercises the runtime error/reporting path for present-table lookups and absent mappings.

## Risks
- Tests may depend on exact runtime diagnostics for absent data and on whether unified shared memory suppresses present failures.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compile-generic -fopenmp-version=51` | `// RUN: %libomptarget-run-fail-generic 2>&1 \` | `// RUN: | %fcheck-generic`
- Check expectations include: `// CHECK: &s.x = 0x[[#%x,HOST_ADDR:]], size = [[#%u,SIZE:]]` | `// CHECK: s.x is present: 0` | `// CHECK: s.x = 1{{$}}` | `// CHECK: omptarget message: device mapping required by 'present' map type modifier does not exist for host address 0x{{0*}}[[#HOST_ADDR]] ([[#SIZE]] bytes)` | `// CHECK: omptarget error: Call to getTargetPointer returned null pointer ('present' map type modifier).` plus 1 more
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
