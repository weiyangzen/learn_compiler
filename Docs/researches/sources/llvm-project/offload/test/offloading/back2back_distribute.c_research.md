# Research: sources/llvm-project/offload/test/offloading/back2back_distribute.c

## Purpose
This file validates general libomptarget offloading behavior in `sources/llvm-project/offload/test/offloading/back2back_distribute.c`. It exercises 7 OpenMP directive(s), with the main surface around `#pragma omp target enter data map(to:a[:MAX_N],b[:MAX_N],c[:MAX_N],d[:MAX_N])`. The executable entry/control helpers include `main, reset_input`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `printf`
- Functions/control helpers defined here: `main`, `reset_input`
- OpenMP directives/clauses under test include `#pragma omp target enter data map(to:a[:MAX_N],b[:MAX_N],c[:MAX_N],d[:MAX_N])`; `#pragma omp target update to(a[:n],b[:n],c[:n],d[:n])`; `#pragma omp target`; `#pragma omp teams num_teams(tms) thread_limit(ths)`; `#pragma omp distribute parallel for` and 2 additional directive(s).

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Control explicitly creates device mappings with `target enter data` before later target execution or update/exit operations.
- Host/device synchronization is made explicit through `target update`, so stale-copy and direction bugs are visible.
- Device-side work is parallelized with teams/distribute/parallel-for constructs, making mapping correctness observable across many elements.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<omp.h>`, `<stdio.h>`, `<stdlib.h>`
- Depends on OpenMP runtime declarations from `omp.h` and libomptarget device runtime behavior.
- Lit feature gating: // UNSUPPORTED: intelgpu

## Integration Points
- Integrates with the broader libomptarget execution path: target region launch, device RTL selection, and host fallback/diagnostic behavior.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.

## Risks
- The main risk is that target offload fallback, device availability, or runtime diagnostic changes can make the test pass without exercising the intended device path.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compile-generic -O3 && %libomptarget-run-generic | %fcheck-generic`
- Check expectations include: `// UNSUPPORTED: intelgpu` | `// CHECK: Succeeded`
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
