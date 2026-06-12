# Research: sources/llvm-project/offload/test/mapping/map_ordering_ptee_tgt_data_alloc_tgt_mapper_present_delete_from_to.c

## Purpose
This file validates user-declared mapper expansion and nested member mapping, `present` map modifier behavior, ordered processing of overlapping map clauses, regression coverage for a previously reported offloading issue in `sources/llvm-project/offload/test/mapping/map_ordering_ptee_tgt_data_alloc_tgt_mapper_present_delete_from_to.c`. It exercises 3 OpenMP directive(s), with the main surface around `#pragma omp declare mapper(my_mapper : S s) map(alloc : s.p)`. The executable entry/control helpers include `main`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `printf`
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp declare mapper(my_mapper : S s) map(alloc : s.p)`; `#pragma omp target data map(alloc : x) // (1)`; `#pragma omp target map(mapper(my_mapper), tofrom : s1) // (2)`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- A scoped `target data` region bounds mapping lifetime and tests how nested target regions observe those mappings.
- Mapper declarations are resolved before the target construct, and their expanded component maps determine the runtime mapping table entries.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<stdio.h>`
- Lit feature gating: // REQUIRES: libomptarget-debug; // UNSUPPORTED: true

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Connects Clang OpenMP mapper lowering with runtime map entry ordering and component expansion.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.
- Exercises the runtime error/reporting path for present-table lookups and absent mappings.

## Risks
- Map entry ordering is fragile: changes in clause lowering can silently reorder overlapping pointer, pointee, mapper, or present entries.
- Mapper expansion bugs can mis-handle nested components, arrays, pointer subscripts, or default mapper selection.
- Tests may depend on exact runtime diagnostics for absent data and on whether unified shared memory suppresses present failures.
- Regression intent is encoded in a compact reproducer; simplifying it can remove the exact historical failure trigger.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compile-generic -fopenmp-version=60` | `// RUN: %libomptarget-run-generic 2>&1 \` | `// RUN: | %fcheck-generic -check-prefix=CHECK` | `// RUN: env LIBOMPTARGET_DEBUG=1 %libomptarget-run-generic 2>&1 \` plus 1 more
- Check expectations include: `// REQUIRES: libomptarget-debug` | `// FIXME: This currently fails, but should start passing once ATTACH-style maps` | `// UNSUPPORTED: true` | `// DEBUG-NOT: omptarget --> Moving {{.*}} bytes (hst:0x{{.*}}) -> (tgt:0x{{.*}})` | `// NOTE: It's ok for this to be 111 under "unified_shared_memory"` plus 4 more
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
