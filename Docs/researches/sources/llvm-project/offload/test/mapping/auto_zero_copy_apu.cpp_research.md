# Research: sources/llvm-project/offload/test/mapping/auto_zero_copy_apu.cpp

## Purpose
This file validates APU auto zero-copy mapping diagnostics and behavior in `sources/llvm-project/offload/test/mapping/auto_zero_copy_apu.cpp`. It exercises 1 OpenMP directive(s), with the main surface around `#pragma omp target teams distribute parallel for map(tofrom : a[ : n])`. The executable entry/control helpers include `main`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `printf`
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp target teams distribute parallel for map(tofrom : a[ : n])`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Device-side work is parallelized with teams/distribute/parallel-for constructs, making mapping correctness observable across many elements.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<cstdio>`
- Relies on environment-controlled APU/zero-copy execution paths such as `HSA_XNACK` or `OMPX_APU_MAPS`.
- Uses `LIBOMPTARGET_INFO` diagnostics as an observable dependency.
- Lit feature gating: // REQUIRES: amdgpu; // REQUIRES: apu

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.

## Risks
- APU zero-copy coverage is environment-sensitive and can be skipped or misread if XNACK/APU diagnostics change.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compilexx-generic` | `// RUN: env HSA_XNACK=1 LIBOMPTARGET_INFO=30 %libomptarget-run-generic 2>&1 \` | `// RUN: | %fcheck-generic -check-prefix=INFO_ZERO -check-prefix=CHECK` | `// RUN: %libomptarget-compilexx-generic` plus 2 more
- Check expectations include: `// REQUIRES: amdgpu` | `// REQUIRES: apu` | `// INFO_ZERO: Return HstPtrBegin 0x{{.*}} Size=4096 for unified shared memory` | `// INFO_ZERO: Return HstPtrBegin 0x{{.*}} Size=4096 for unified shared memory` | `// INFO_COPY: Creating new map entry with HstPtrBase=0x{{.*}}, HstPtrBegin=0x{{.*}}, TgtAllocBegin=0x{{.*}}, TgtPtrBegin=0x{{.*}}, Size=4096,` plus 4 more
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
