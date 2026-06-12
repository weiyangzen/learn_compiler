# Research: sources/llvm-project/offload/test/mapping/declare_mapper_nested_default_mappers_array_subscript.cpp

## Purpose
This file validates user-declared mapper expansion and nested member mapping in `sources/llvm-project/offload/test/mapping/declare_mapper_nested_default_mappers_array_subscript.cpp`. It exercises 3 OpenMP directive(s), with the main surface around `#pragma omp declare mapper(C1 s) map(to : s.a) map(from : s.b[0 : 2])`. The executable entry/control helpers include `main`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `printf`
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp declare mapper(C1 s) map(to : s.a) map(from : s.b[0 : 2])`; `#pragma omp declare mapper(C s) map(to : s.a, s.c) map(from : s.b[0 : 2])`; `#pragma omp target map(tofrom : sa[1]) firstprivate(p)`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Mapper declarations are resolved before the target construct, and their expanded component maps determine the runtime mapping table entries.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<cstdio>`, `<cstdlib>`
- CUDA-oriented compilation path is part of the test surface when selected by lit substitutions.

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Connects Clang OpenMP mapper lowering with runtime map entry ordering and component expansion.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.

## Risks
- Mapper expansion bugs can mis-handle nested components, arrays, pointer subscripts, or default mapper selection.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compilexx-run-and-check-aarch64-unknown-linux-gnu` | `// RUN: %libomptarget-compilexx-run-and-check-powerpc64-ibm-linux-gnu` | `// RUN: %libomptarget-compilexx-run-and-check-powerpc64le-ibm-linux-gnu` | `// RUN: %libomptarget-compilexx-run-and-check-x86_64-unknown-linux-gnu` plus 1 more
- Check expectations include: `// CHECK: 111 222 777 20.00000 1` | `// CHECK: 222 777 0` | `// CHECK: 333 222 777 40.00000 1`
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
