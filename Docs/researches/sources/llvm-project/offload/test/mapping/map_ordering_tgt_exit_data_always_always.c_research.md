# Research: sources/llvm-project/offload/test/mapping/map_ordering_tgt_exit_data_always_always.c

## Purpose
This file validates `present` map modifier behavior, ordered processing of overlapping map clauses in `sources/llvm-project/offload/test/mapping/map_ordering_tgt_exit_data_always_always.c`. It exercises 4 OpenMP directive(s), with the main surface around `#pragma omp target data map(alloc : x)`. The executable entry/control helpers include `main`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `printf`
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp target data map(alloc : x)`; `#pragma omp target enter data map(alloc : x) map(to : x)`; `#pragma omp target map(present, alloc : x)`; `#pragma omp target exit data map(always, from : x) map(always, from : x)`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Control explicitly creates device mappings with `target enter data` before later target execution or update/exit operations.
- A scoped `target data` region bounds mapping lifetime and tests how nested target regions observe those mappings.
- Mapping teardown is explicit through `target exit data`, often checking `from`, `release`, or `delete` semantics at exit.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<stdio.h>`
- Lit feature gating: // REQUIRES: libomptarget-debug

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.
- Exercises the runtime error/reporting path for present-table lookups and absent mappings.

## Risks
- Map entry ordering is fragile: changes in clause lowering can silently reorder overlapping pointer, pointee, mapper, or present entries.
- Tests may depend on exact runtime diagnostics for absent data and on whether unified shared memory suppresses present failures.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compile-generic` | `// RUN: env LIBOMPTARGET_DEBUG=1 %libomptarget-run-generic 2>&1 \` | `// RUN: | %fcheck-generic -check-prefix=DEBUG -check-prefix=CHECK`
- Check expectations include: `// REQUIRES: libomptarget-debug` | `// DEBUG-NOT: omptarget --> Moving {{.*}} bytes (hst:0x{{.*}}) -> (tgt:0x{{.*}})` | `// DEBUG: omptarget --> Moving {{.*}} bytes (tgt:0x{{.*}}) -> (hst:0x{{.*}})` | `// DEBUG-NOT: omptarget --> Moving {{.*}} bytes` | `printf("After tgt exit data: %d\n", x); // CHECK: After tgt exit data: 222`
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
