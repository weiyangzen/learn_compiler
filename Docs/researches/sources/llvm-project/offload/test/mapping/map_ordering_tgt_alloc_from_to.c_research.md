# Research: sources/llvm-project/offload/test/mapping/map_ordering_tgt_alloc_from_to.c

## Purpose
This file validates ordered processing of overlapping map clauses in `sources/llvm-project/offload/test/mapping/map_ordering_tgt_alloc_from_to.c`. It exercises 1 OpenMP directive(s), with the main surface around `#pragma omp target map(alloc : x) map(from : x) map(to : x) map(alloc : x)`. The executable entry/control helpers include `main`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `printf`
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp target map(alloc : x) map(from : x) map(to : x) map(alloc : x)`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.
- Directive order in source is significant: `#pragma omp target map(alloc : x) map(from : x) map(to : x) map(alloc : x)`

## Dependencies
- Includes: `<stdio.h>`
- Lit feature gating: // REQUIRES: libomptarget-debug

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.

## Risks
- Map entry ordering is fragile: changes in clause lowering can silently reorder overlapping pointer, pointee, mapper, or present entries.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compile-generic` | `// RUN: env LIBOMPTARGET_DEBUG=1 %libomptarget-run-generic 2>&1 \` | `// RUN: | %fcheck-generic -check-prefix=DEBUG -check-prefix=CHECK`
- Check expectations include: `// REQUIRES: libomptarget-debug` | `// DEBUG: omptarget --> HstPtrBegin 0x[[#%x,HOST_ADDR:]] was newly allocated for the current region` | `// DEBUG: omptarget --> Moving {{.*}} bytes (hst:0x{{0*}}[[#HOST_ADDR]]) -> (tgt:0x{{.*}})` | `printf("After tgt: %d\n", x); // CHECK: After tgt: 222`
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
