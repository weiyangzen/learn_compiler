# Research: sources/llvm-project/offload/test/mapping/map_ordering_tgt_exit_data_from_mapper_overlap.c

## Purpose
This file validates user-declared mapper expansion and nested member mapping, `present` map modifier behavior, ordered processing of overlapping map clauses in `sources/llvm-project/offload/test/mapping/map_ordering_tgt_exit_data_from_mapper_overlap.c`. It exercises 4 OpenMP directive(s), with the main surface around `#pragma omp declare mapper(my_mapper : S2 s2) map(tofrom : s2.a)`. The executable entry/control helpers include `main`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `printf`
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp declare mapper(my_mapper : S2 s2) map(tofrom : s2.a)`; `#pragma omp target enter data map(alloc : s1)`; `#pragma omp target map(present, alloc : s1)`; `#pragma omp target exit data map(from : s1) map(mapper(my_mapper), from : s1.s2)`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Control explicitly creates device mappings with `target enter data` before later target execution or update/exit operations.
- Mapping teardown is explicit through `target exit data`, often checking `from`, `release`, or `delete` semantics at exit.
- Mapper declarations are resolved before the target construct, and their expanded component maps determine the runtime mapping table entries.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<stdio.h>`
- Lit feature gating: // REQUIRES: libomptarget-debug

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Connects Clang OpenMP mapper lowering with runtime map entry ordering and component expansion.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.
- Exercises the runtime error/reporting path for present-table lookups and absent mappings.

## Risks
- Map entry ordering is fragile: changes in clause lowering can silently reorder overlapping pointer, pointee, mapper, or present entries.
- Mapper expansion bugs can mis-handle nested components, arrays, pointer subscripts, or default mapper selection.
- Tests may depend on exact runtime diagnostics for absent data and on whether unified shared memory suppresses present failures.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compile-generic` | `// RUN: %libomptarget-run-generic 2>&1 \` | `// RUN: | %fcheck-generic -check-prefix=CHECK` | `// RUN: env LIBOMPTARGET_DEBUG=1 %libomptarget-run-generic 2>&1 \` plus 1 more
- Check expectations include: `// REQUIRES: libomptarget-debug` | `// DEBUG: omptarget --> Tracking released entry: HstPtr=0x[[#%x,HOST_ADDR:]], Size=[[#%u,SIZE:]], ForceDelete=0` | `// DEBUG: omptarget --> Moving {{.*}} bytes (tgt:0x{{.*}}) -> (hst:0x{{.*}})` | `// DEBUG: omptarget --> Pointer HstPtr=0x{{0*}}[[#HOST_ADDR]] falls within a range previously released` | `// DEBUG: omptarget --> Moving [[#SIZE]] bytes (tgt:0x{{.*}}) -> (hst:0x{{0*}}[[#HOST_ADDR]])` plus 1 more
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
