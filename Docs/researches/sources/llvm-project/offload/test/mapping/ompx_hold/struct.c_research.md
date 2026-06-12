# Research: sources/llvm-project/offload/test/mapping/ompx_hold/struct.c

## Purpose
This file validates `present` map modifier behavior, LLVM `ompx_hold` extension lifetime behavior in `sources/llvm-project/offload/test/mapping/ompx_hold/struct.c`. It exercises 22 OpenMP directive(s), with the main surface around `#pragma omp begin declare target`. The executable entry/control helpers include `copy_name, main`. Local data shapes include `S, present`.

## Important APIs/Data Structures
- Data structures/classes declared locally: `S`, `present`
- Runtime/library APIs observed: `omp_get_default_device`, `omp_target_is_present`, `printf`
- Functions/control helpers defined here: `copy_name`, `main`
- OpenMP directives/clauses under test include `#pragma omp begin declare target`; `#pragma omp end declare target`; `#pragma omp target data map(tofrom : s) map(ompx_hold, tofrom : s.i)`; `#pragma omp target map(tofrom : s)`; `#pragma omp target exit data map(delete : s, s.i)` and 17 additional directive(s).

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- A scoped `target data` region bounds mapping lifetime and tests how nested target regions observe those mappings.
- Mapping teardown is explicit through `target exit data`, often checking `from`, `release`, or `delete` semantics at exit.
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
- The main risk is that target offload fallback, device availability, or runtime diagnostic changes can make the test pass without exercising the intended device path.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compile-generic -fopenmp-extensions` | `// RUN: %libomptarget-run-generic | %fcheck-generic -strict-whitespace`
- Check expectations include: `// CHECK: presence of s, s.i, s.j: 0, 0, 0` | `// CHECK-LABEL: check:{{.*}}` | `// CHECK-NEXT: presence of s, s.i, s.j: 1, 1, 1` | `// CHECK-NEXT: presence of s, s.i, s.j: 1, 1, 1` | `// CHECK-NEXT: values of s.i, s.j: 20, 30` plus 34 more
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
