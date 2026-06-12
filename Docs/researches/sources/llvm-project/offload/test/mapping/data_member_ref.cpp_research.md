# Research: sources/llvm-project/offload/test/mapping/data_member_ref.cpp

## Purpose
This file validates OpenMP target mapping/runtime behavior in `sources/llvm-project/offload/test/mapping/data_member_ref.cpp`. It exercises 3 OpenMP directive(s), with the main surface around `#pragma omp target map(Bar.VRef) map(from : D1, D2)`. The executable entry/control helpers include `main`. Local data shapes include `Foo, View, ViewPtr`.

## Important APIs/Data Structures
- Data structures/classes declared locally: `Foo`, `View`, `ViewPtr`
- Runtime/library APIs observed: `printf`
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp target map(Bar.VRef) map(from : D1, D2)`; `#pragma omp target map(Bar) map(Bar.VRef) map(from : D1, D2)`; `#pragma omp target map(Baz.VRef.Data) map(*Baz.VRef.Data) map(V1.Data[0 : 0])`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.
- Directive order in source is significant: `#pragma omp target map(Bar.VRef) map(from : D1, D2)` -> `#pragma omp target map(Bar) map(Bar.VRef) map(from : D1, D2)` -> `#pragma omp target map(Baz.VRef.Data) map(*Baz.VRef.Data) map(V1.Data[0 : 0])`

## Dependencies
- Includes: `<stdio.h>`

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.

## Risks
- The main risk is that target offload fallback, device availability, or runtime diagnostic changes can make the test pass without exercising the intended device path.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compilexx-run-and-check-generic`
- Check expectations include: `// CHECK: Host 123456.` | `// CHECK: Device 123456.` | `// CHECK: Device 654321.` | `// CHECK: Host 654321 654321.` | `// CHECK: Host 123456.` plus 7 more
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
