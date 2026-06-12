# Research: sources/llvm-project/offload/test/mapping/map_both_pointer_pointee.c

## Purpose
This file validates OpenMP `use_device_addr` address substitution semantics in `sources/llvm-project/offload/test/mapping/map_both_pointer_pointee.c`. It exercises 9 OpenMP directive(s), with the main surface around `#pragma omp declare target`. The executable entry/control helpers include `main`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `free`, `malloc`, `printf`
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp declare target`; `#pragma omp end declare target`; `#pragma omp target map(ptr1, ptr1[ : 100])`; `#pragma omp target data map(ptr1[ : 5])`; `#pragma omp target map(ptr1[2], ptr1, ptr1[3]) map(ptr2, ptr2[2])` and 4 additional directive(s).

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- A scoped `target data` region bounds mapping lifetime and tests how nested target regions observe those mappings.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<stdio.h>`, `<stdlib.h>`
- Lit feature gating: // REQUIRES: unified_shared_memory; // UNSUPPORTED: amdgcn-amd-amdhsa; // XFAIL: intelgpu

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.
- Tests pointer/address substitution across host variables and device addresses inside `target data` or `target` regions.

## Risks
- The main risk is that target offload fallback, device availability, or runtime diagnostic changes can make the test pass without exercising the intended device path.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compile-run-and-check-generic`
- Check expectations include: `// REQUIRES: unified_shared_memory` | `// UNSUPPORTED: amdgcn-amd-amdhsa` | `// XFAIL: intelgpu` | `// CHECK: 6` | `// CHECK: 7 7 9` plus 5 more
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
