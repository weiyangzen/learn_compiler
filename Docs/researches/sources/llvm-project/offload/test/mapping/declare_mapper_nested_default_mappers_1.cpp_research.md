# Research: sources/llvm-project/offload/test/mapping/declare_mapper_nested_default_mappers_1.cpp

## Purpose
This file validates user-declared mapper expansion and nested member mapping in `sources/llvm-project/offload/test/mapping/declare_mapper_nested_default_mappers_1.cpp`. It exercises 2 OpenMP directive(s), with the main surface around `#pragma omp declare mapper(C s) map(to : s.a)`. The executable entry/control helpers include `main, printf`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `printf`
- Functions/control helpers defined here: `main`, `printf`
- OpenMP directives/clauses under test include `#pragma omp declare mapper(C s) map(to : s.a)`; `#pragma omp target map(tofrom : sa[0 : 2])`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Mapper declarations are resolved before the target construct, and their expanded component maps determine the runtime mapping table entries.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Lit feature gating: // UNSUPPORTED: amdgcn-amd-amdhsa; // XFAIL: intelgpu

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Connects Clang OpenMP mapper lowering with runtime map entry ordering and component expansion.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.

## Risks
- Mapper expansion bugs can mis-handle nested components, arrays, pointer subscripts, or default mapper selection.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compilexx-run-and-check-generic`
- Check expectations include: `// UNSUPPORTED: amdgcn-amd-amdhsa` | `// XFAIL: intelgpu` | `// CHECK: 111 222` | `// CHECK: 111` | `// CHECK: 333 444` plus 1 more
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
