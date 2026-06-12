# Research: sources/llvm-project/offload/test/mapping/use_device_addr/target_wrong_use_device_addr.c

## Purpose
This file validates OpenMP `use_device_addr` address substitution semantics in `sources/llvm-project/offload/test/mapping/use_device_addr/target_wrong_use_device_addr.c`. It exercises 2 OpenMP directive(s), with the main surface around `#pragma omp target data map(to : x[0 : 10])`. The executable entry/control helpers include `main`.

## Important APIs/Data Structures
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp target data map(to : x[0 : 10])`; `#pragma omp target data use_device_addr(x)`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- A scoped `target data` region bounds mapping lifetime and tests how nested target regions observe those mappings.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<stdio.h>`
- CUDA-oriented compilation path is part of the test surface when selected by lit substitutions.
- Uses `LIBOMPTARGET_INFO` diagnostics as an observable dependency.
- Lit feature gating: // UNSUPPORTED: nvptx64-nvidia-cuda-LTO

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.
- Tests pointer/address substitution across host variables and device addresses inside `target data` or `target` regions.

## Risks
- Address-substitution behavior differs between existing mappings and fallback paths; nullification/preservation cases must remain distinct.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compile-generic -fopenmp-version=51 -g` | `// RUN: env LIBOMPTARGET_INFO=64 %libomptarget-run-generic 2>&1 \` | `// RUN: | %fcheck-generic`
- Check expectations include: `// FIXME: Fails due to optimized debugging in 'ptxas'` | `// UNSUPPORTED: nvptx64-nvidia-cuda-LTO` | `// CHECK: host addr=0x[[#%x,HOST_ADDR:]]` | `// CHECK: omptarget device 0 info: variable x does not have a valid device` | `// CHECK: device addr=0x[[#HOST_ADDR]]`
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
