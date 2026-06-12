# Research: sources/llvm-project/offload/test/mapping/target_has_device_addr.c

## Purpose
This file validates OpenMP `use_device_addr` address substitution semantics in `sources/llvm-project/offload/test/mapping/target_has_device_addr.c`. It exercises 9 OpenMP directive(s), with the main surface around `#pragma omp target has_device_addr(A[FROM : LENGTH]) map(A_dev)`. The executable entry/control helpers include `bar, foo, main, moo, xoo`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `malloc`, `omp_get_default_device`, `omp_target_alloc`, `printf`
- Functions/control helpers defined here: `bar`, `foo`, `main`, `moo`, `xoo`, `zoo`
- OpenMP directives/clauses under test include `#pragma omp target has_device_addr(A[FROM : LENGTH]) map(A_dev)`; `#pragma omp target data map(tofrom : xp[0 : 2]) use_device_addr(xp[0 : 2])`; `#pragma omp target has_device_addr(xp[0 : 2])`; `#pragma omp target data map(tofrom : b[1]) use_device_addr(b[1])`; `#pragma omp target has_device_addr(b[1])` and 4 additional directive(s).

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- A scoped `target data` region bounds mapping lifetime and tests how nested target regions observe those mappings.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<omp.h>`, `<stdio.h>`, `<stdlib.h>`
- Depends on OpenMP runtime declarations from `omp.h` and libomptarget device runtime behavior.
- Lit feature gating: // UNSUPPORTED: amdgcn-amd-amdhsa; // UNSUPPORTED: intelgpu

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Calls OpenMP target runtime APIs directly, linking source expectations to `libomp`/`libomptarget` API contracts.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.
- Tests pointer/address substitution across host variables and device addresses inside `target data` or `target` regions.

## Risks
- The main risk is that target offload fallback, device availability, or runtime diagnostic changes can make the test pass without exercising the intended device path.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compile-generic -fopenmp-version=51` | `// RUN: %libomptarget-run-generic 2>&1 \` | `// RUN: | %fcheck-generic`
- Check expectations include: `// UNSUPPORTED: amdgcn-amd-amdhsa` | `// UNSUPPORTED: intelgpu` | `// CHECK: Success` | `// CHECK: 222` | `// CHECK: 222` plus 6 more
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
