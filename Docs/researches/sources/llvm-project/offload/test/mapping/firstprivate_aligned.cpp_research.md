# Research: sources/llvm-project/offload/test/mapping/firstprivate_aligned.cpp

## Purpose
This file validates regression coverage for a previously reported offloading issue in `sources/llvm-project/offload/test/mapping/firstprivate_aligned.cpp`. It exercises 2 OpenMP directive(s), with the main surface around `#pragma omp target firstprivate(z1, y, z2) map(from : ry, rx) map(to : x)`. The executable entry/control helpers include `main, test`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `printf`
- Functions/control helpers defined here: `main`, `test`
- OpenMP directives/clauses under test include `#pragma omp target firstprivate(z1, y, z2) map(from : ry, rx) map(to : x)`; `#pragma omp target firstprivate(z1, y, z2) map(from : ry, rx) map(to : x)`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.
- Directive order in source is significant: `#pragma omp target firstprivate(z1, y, z2) map(from : ry, rx) map(to : x)` -> `#pragma omp target firstprivate(z1, y, z2) map(from : ry, rx) map(to : x)`

## Dependencies
- Includes: `<stdio.h>`

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.

## Risks
- Regression intent is encoded in a compact reproducer; simplifying it can remove the exact historical failure trigger.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compilexx-generic -O3 && %libomptarget-run-generic`
- Check expectations include: `// CHECK: rx: 16, ry: 16;` | `// CHECK: rx: 16, ry: 16;` | `// CHECK: rx: 16, ry: 16;` | `// CHECK: rx: 16, ry: 16;`
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
