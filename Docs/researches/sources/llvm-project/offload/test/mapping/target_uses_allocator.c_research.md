# Research: sources/llvm-project/offload/test/mapping/target_uses_allocator.c

## Purpose
This file validates OpenMP target mapping/runtime behavior in `sources/llvm-project/offload/test/mapping/target_uses_allocator.c`. It exercises 4 OpenMP directive(s), with the main surface around `#pragma omp target map(tofrom : errors) uses_allocators(alloc(traits))`. The executable entry/control helpers include `main, test_omp_aligned_alloc_on_device`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `omp_aligned_alloc`, `omp_allocator_handle_t`, `omp_alloctrait_t`, `omp_atk_access`, `omp_atk_alignment`, `omp_default_mem_space`, `omp_destroy_allocator`, `omp_free`, `omp_init_allocator`, `omp_memspace_handle_t`, `printf`
- Functions/control helpers defined here: `main`, `test_omp_aligned_alloc_on_device`
- OpenMP directives/clauses under test include `#pragma omp target map(tofrom : errors) uses_allocators(alloc(traits))`; `#pragma omp parallel for simd simdlen(16) aligned(x : 64)`; `#pragma omp parallel for simd simdlen(16) aligned(x : 64)`; `#pragma omp atomic write`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Device-side work is parallelized with teams/distribute/parallel-for constructs, making mapping correctness observable across many elements.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<omp.h>`, `<stdio.h>`
- Depends on OpenMP runtime declarations from `omp.h` and libomptarget device runtime behavior.
- CUDA-oriented compilation path is part of the test surface when selected by lit substitutions.
- Lit feature gating: // UNSUPPORTED: amdgcn-amd-amdhsa; // UNSUPPORTED: nvptx64-nvidia-cuda; // UNSUPPORTED: nvptx64-nvidia-cuda-LTO; // XFAIL: intelgpu

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.

## Risks
- The main risk is that target offload fallback, device availability, or runtime diagnostic changes can make the test pass without exercising the intended device path.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compile-run-and-check-generic`
- Check expectations include: `// FIXME: https://github.com/llvm/llvm-project/issues/77841` | `// UNSUPPORTED: amdgcn-amd-amdhsa` | `// UNSUPPORTED: nvptx64-nvidia-cuda` | `// UNSUPPORTED: nvptx64-nvidia-cuda-LTO` | `// XFAIL: intelgpu` plus 1 more
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
