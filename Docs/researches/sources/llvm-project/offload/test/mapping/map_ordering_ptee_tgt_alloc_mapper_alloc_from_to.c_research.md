# Research: sources/llvm-project/offload/test/mapping/map_ordering_ptee_tgt_alloc_mapper_alloc_from_to.c

## Purpose
This file validates user-declared mapper expansion and nested member mapping, ordered processing of overlapping map clauses in `sources/llvm-project/offload/test/mapping/map_ordering_ptee_tgt_alloc_mapper_alloc_from_to.c`. It exercises 2 OpenMP directive(s), with the main surface around `#pragma omp declare mapper(my_mapper : S s) map(alloc : s.p, s.p[0 : 10])`. The executable entry/control helpers include `main`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `printf`
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp declare mapper(my_mapper : S s) map(alloc : s.p, s.p[0 : 10])`; `#pragma omp target map(alloc : s1.p[0 : 10])`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Mapper declarations are resolved before the target construct, and their expanded component maps determine the runtime mapping table entries.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<stdio.h>`
- Lit feature gating: // REQUIRES: libomptarget-debug

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Connects Clang OpenMP mapper lowering with runtime map entry ordering and component expansion.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.

## Risks
- Map entry ordering is fragile: changes in clause lowering can silently reorder overlapping pointer, pointee, mapper, or present entries.
- Mapper expansion bugs can mis-handle nested components, arrays, pointer subscripts, or default mapper selection.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compile-generic` | `// RUN: %libomptarget-run-generic 2>&1 \` | `// RUN: | %fcheck-generic -check-prefix=CHECK` | `// RUN: env LIBOMPTARGET_DEBUG=1 %libomptarget-run-generic 2>&1 \` plus 1 more
- Check expectations include: `// REQUIRES: libomptarget-debug` | `// DEBUG: omptarget --> HstPtrBegin 0x[[#%x,HOST_ADDRX:]] was newly allocated for the current region` | `// DEBUG: omptarget --> Moving [[#%u,SIZEX:]] bytes (hst:0x{{0*}}[[#HOST_ADDRX]]) -> (tgt:0x{{.*}})` | `// DEBUG: omptarget --> Found skipped FROM entry: HstPtr=0x{{0*}}[[#HOST_ADDRX]] size=[[#SIZEX]] within region being released` | `// DEBUG: omptarget --> Moving [[#SIZEX]] bytes (tgt:0x{{.*}}) -> (hst:0x{{0*}}[[#HOST_ADDRX]])` plus 1 more
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
