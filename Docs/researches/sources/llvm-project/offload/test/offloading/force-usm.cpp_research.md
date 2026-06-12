# Research: sources/llvm-project/offload/test/offloading/force-usm.cpp

## Purpose
This file validates general libomptarget offloading behavior in `sources/llvm-project/offload/test/offloading/force-usm.cpp`. It exercises 3 OpenMP directive(s), with the main surface around `#pragma omp declare target`. The executable entry/control helpers include `main`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `assert`, `malloc`, `printf`
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp declare target`; `#pragma omp end declare target`; `#pragma omp target map(pGI[ : 1], GI)`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Assertions are used as hard control-flow guards for expected values or runtime status.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<cassert>`, `<cstdio>`, `<cstdlib>`
- CUDA-oriented compilation path is part of the test surface when selected by lit substitutions.
- Relies on environment-controlled APU/zero-copy execution paths such as `HSA_XNACK` or `OMPX_APU_MAPS`.
- Uses `LIBOMPTARGET_INFO` diagnostics as an observable dependency.
- Lit feature gating: // REQUIRES: unified_shared_memory; // UNSUPPORTED: nvptx64-nvidia-cuda; // UNSUPPORTED: nvptx64-nvidia-cuda-LTO; // UNSUPPORTED: intelgpu

## Integration Points
- Integrates with the broader libomptarget execution path: target region launch, device RTL selection, and host fallback/diagnostic behavior.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.

## Risks
- The main risk is that target offload fallback, device availability, or runtime diagnostic changes can make the test pass without exercising the intended device path.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compilexx-generic` | `// RUN: env LIBOMPTARGET_INFO=32 %libomptarget-run-generic 2>&1 | %fcheck-generic --check-prefix=NO-USM` | `// RUN: %libomptarget-compilexxx-generic-force-usm` | `// RUN: env HSA_XNACK=1 LIBOMPTARGET_INFO=32 \` plus 1 more
- Check expectations include: `// REQUIRES: unified_shared_memory` | `// UNSUPPORTED: nvptx64-nvidia-cuda` | `// UNSUPPORTED: nvptx64-nvidia-cuda-LTO` | `// UNSUPPORTED: intelgpu` | `// NO-USM: omptarget device 0 info: Copying data from host to device, HstPtr={{.*}}, TgtPtr={{.*}}, Size=4` plus 8 more
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
