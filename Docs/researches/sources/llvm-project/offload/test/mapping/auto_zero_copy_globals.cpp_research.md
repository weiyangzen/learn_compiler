# Research: sources/llvm-project/offload/test/mapping/auto_zero_copy_globals.cpp

## Purpose
This file validates APU auto zero-copy mapping diagnostics and behavior in `sources/llvm-project/offload/test/mapping/auto_zero_copy_globals.cpp`. It exercises 5 OpenMP directive(s), with the main surface around `#pragma omp begin declare target`. The executable entry/control helpers include `main`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `printf`
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp begin declare target`; `#pragma omp end declare target`; `#pragma omp target update to(z[ : 10])`; `#pragma omp target map(to : k[ : 5]) map(always, tofrom : x) map(tofrom : y)`; `#pragma omp target update from(z[ : 10])`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Host/device synchronization is made explicit through `target update`, so stale-copy and direction bugs are visible.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<cstdint>`, `<cstdio>`
- Relies on environment-controlled APU/zero-copy execution paths such as `HSA_XNACK` or `OMPX_APU_MAPS`.
- Uses `LIBOMPTARGET_INFO` diagnostics as an observable dependency.
- Lit feature gating: // REQUIRES: amdgpu; // REQUIRES: unified_shared_memory

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.

## Risks
- APU zero-copy coverage is environment-sensitive and can be skipped or misread if XNACK/APU diagnostics change.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compilexx-generic` | `// RUN: env OMPX_APU_MAPS=1 HSA_XNACK=1 LIBOMPTARGET_INFO=60 %libomptarget-run-generic 2>&1 \` | `// RUN: | %fcheck-generic -check-prefix=CHECK`
- Check expectations include: `// REQUIRES: amdgpu` | `// REQUIRES: unified_shared_memory` | `/// CHECK-NOT: Copying data from device to host, TgtPtr={{.*}}, HstPtr={{.*}},` | `/// CHECK: Copying data from device to host, TgtPtr={{.*}}, HstPtr={{.*}},` | `/// CHECK: Copying data from device to host, TgtPtr={{.*}}, HstPtr={{.*}},` plus 1 more
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
