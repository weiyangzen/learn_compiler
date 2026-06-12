# Research: sources/llvm-project/offload/test/mapping/map_structptr_and_member_global.c

## Purpose
This file validates `present` map modifier behavior in `sources/llvm-project/offload/test/mapping/map_structptr_and_member_global.c`. It exercises 8 OpenMP directive(s), with the main surface around `#pragma omp target enter data map(to : s)`. The executable entry/control helpers include `f1, main`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `omp_get_default_device`, `omp_get_mapped_ptr`, `printf`
- Functions/control helpers defined here: `f1`, `main`
- OpenMP directives/clauses under test include `#pragma omp target enter data map(to : s)`; `#pragma omp target enter data map(to : ps, ps->x)`; `#pragma omp target map(ps->x) map(to : ps_mappedptr, s0_mappedptr, s0_hostaddr)`; `#pragma omp target map(to : ps->x, ps)`; `#pragma omp target map(to : ps, ps->x)` and 3 additional directive(s).

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Control explicitly creates device mappings with `target enter data` before later target execution or update/exit operations.
- Mapping teardown is explicit through `target exit data`, often checking `from`, `release`, or `delete` semantics at exit.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<omp.h>`, `<stdio.h>`
- Depends on OpenMP runtime declarations from `omp.h` and libomptarget device runtime behavior.
- Lit feature gating: // REQUIRES: libc; // XFAIL: intelgpu

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.
- Exercises the runtime error/reporting path for present-table lookups and absent mappings.

## Risks
- Tests may depend on exact runtime diagnostics for absent data and on whether unified shared memory suppresses present failures.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compile-run-and-check-generic`
- Check expectations include: `// REQUIRES: libc` | `// XFAIL: intelgpu` | `// CHECK: ps_mappedptr != null` | `// CHECK: s0_mappedptr != null` | `// CHECK: 111 0 1 0` plus 5 more
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
