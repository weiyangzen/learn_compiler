# Research: sources/llvm-project/offload/test/mapping/map_ptr_then_ptee_then_attach.c

## Purpose
This file validates `present` map modifier behavior in `sources/llvm-project/offload/test/mapping/map_ptr_then_ptee_then_attach.c`. It exercises 5 OpenMP directive(s), with the main surface around `#pragma omp target enter data map(to : p)`. The executable entry/control helpers include `f1, main`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `omp_get_default_device`, `omp_get_mapped_ptr`, `printf`
- Functions/control helpers defined here: `f1`, `main`
- OpenMP directives/clauses under test include `#pragma omp target enter data map(to : p)`; `#pragma omp target enter data map(to : x)`; `#pragma omp target enter data map(to : p[0 : 0]) // Implies: attach(auto)`; `#pragma omp target map(present, alloc : p) map(from : p0_deviceaddr)`; `#pragma omp target exit data map(delete : x, p)`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Control explicitly creates device mappings with `target enter data` before later target execution or update/exit operations.
- Mapping teardown is explicit through `target exit data`, often checking `from`, `release`, or `delete` semantics at exit.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<omp.h>`, `<stdio.h>`
- Depends on OpenMP runtime declarations from `omp.h` and libomptarget device runtime behavior.
- Lit feature gating: // REQUIRES: debug

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.
- Exercises the runtime error/reporting path for present-table lookups and absent mappings.

## Risks
- Tests may depend on exact runtime diagnostics for absent data and on whether unified shared memory suppresses present failures.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compile-generic` | `// RUN: env LIBOMPTARGET_TREAT_ATTACH_AUTO_AS_ALWAYS=1 \` | `// RUN: env LIBOMPTARGET_DEBUG=1 \` | `// RUN: %libomptarget-run-generic 2>&1 \` plus 4 more
- Check expectations include: `// REQUIRES: debug` | `// CHECK: p_mappedptr != null` | `// CHECK: x0_mappedptr != null` | `// DEBUG: omptarget --> Treating ATTACH(auto) as ATTACH(always) because LIBOMPTARGET_TREAT_ATTACH_AUTO_AS_ALWAYS is true` | `// CHECK: p0_deviceaddr == x0_mappedptr`
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
