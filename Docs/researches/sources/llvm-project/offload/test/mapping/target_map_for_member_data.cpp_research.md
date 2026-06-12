# Research: sources/llvm-project/offload/test/mapping/target_map_for_member_data.cpp

## Purpose
This file validates OpenMP target mapping/runtime behavior in `sources/llvm-project/offload/test/mapping/target_map_for_member_data.cpp`. It exercises 5 OpenMP directive(s), with the main surface around `#pragma omp target map(res)`. The executable entry/control helpers include `bar, main, printf, run`. Local data shapes include `A, B, BASE, C, X, Y`.

## Important APIs/Data Structures
- Data structures/classes declared locally: `A`, `B`, `BASE`, `C`, `X`, `Y`, `Z`, `descriptor`
- Runtime/library APIs observed: `printf`
- Functions/control helpers defined here: `bar`, `main`, `printf`, `run`
- OpenMP directives/clauses under test include `#pragma omp target map(res)`; `#pragma omp target map(res)`; `#pragma omp target data map(from : d.C)`; `#pragma omp target teams firstprivate(Csize)`; `#pragma omp target map(from : d.A)`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- A scoped `target data` region bounds mapping lifetime and tests how nested target regions observe those mappings.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Dependencies are intentionally small: the test compiles as a standalone C/C++ OpenMP offload source through the `%libomptarget-*` lit substitutions.

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.

## Risks
- The main risk is that target offload fallback, device availability, or runtime diagnostic changes can make the test pass without exercising the intended device path.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compile-generic -fopenmp-version=51` | `// RUN: %libomptarget-run-generic 2>&1 \` | `// RUN: | %fcheck-generic`
- Check expectations include: `// CHECK: 5` | `// CHECK: 5` | `// CHECK 1` | `// CHECK 3`
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
