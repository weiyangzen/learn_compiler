# Research: sources/llvm-project/offload/test/mapping/map_ordering_tgt_alloc_present_tofrom.c

## Purpose
This file validates `present` map modifier behavior, ordered processing of overlapping map clauses, regression coverage for a previously reported offloading issue in `sources/llvm-project/offload/test/mapping/map_ordering_tgt_alloc_present_tofrom.c`. It exercises 1 OpenMP directive(s), with the main surface around `#pragma omp target map(alloc : x) map(present, alloc : x) map(tofrom : x)`. The executable entry/control helpers include `main`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `printf`
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp target map(alloc : x) map(present, alloc : x) map(tofrom : x)`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.
- Directive order in source is significant: `#pragma omp target map(alloc : x) map(present, alloc : x) map(tofrom : x)`

## Dependencies
- Includes: `<stdio.h>`

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.
- Exercises the runtime error/reporting path for present-table lookups and absent mappings.

## Risks
- Map entry ordering is fragile: changes in clause lowering can silently reorder overlapping pointer, pointee, mapper, or present entries.
- Tests may depend on exact runtime diagnostics for absent data and on whether unified shared memory suppresses present failures.
- Regression intent is encoded in a compact reproducer; simplifying it can remove the exact historical failure trigger.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compile-generic` | `// RUN: %libomptarget-run-fail-generic 2>&1 \` | `// RUN: | %fcheck-generic`
- Check expectations include: `// CHECK: addr=0x[[#%x,HOST_ADDR:]], size=[[#%u,SIZE:]]` | `// CHECK: omptarget message: device mapping required by 'present' map type modifier does not exist for host address 0x{{0*}}[[#HOST_ADDR]] ([[#SIZE]] bytes)` | `// CHECK: omptarget error: Pointer 0x{{0*}}[[#HOST_ADDR]] was not present on the device upon entry to the region.` | `// CHECK: omptarget error: Call to targetDataBegin failed, abort target.` | `// CHECK: omptarget error: Failed to process data before launching the kernel.` plus 1 more
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
