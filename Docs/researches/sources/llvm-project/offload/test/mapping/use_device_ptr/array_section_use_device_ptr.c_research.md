# Research: sources/llvm-project/offload/test/mapping/use_device_ptr/array_section_use_device_ptr.c

## Purpose
This file validates OpenMP `use_device_ptr` pointer substitution semantics in `sources/llvm-project/offload/test/mapping/use_device_ptr/array_section_use_device_ptr.c`. It exercises 3 OpenMP directive(s), with the main surface around `#pragma omp target enter data map(to : A[FROM : LENGTH])`. The executable entry/control helpers include `main`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `free`, `malloc`
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp target enter data map(to : A[FROM : LENGTH])`; `#pragma omp target data use_device_ptr(A)`; `#pragma omp target exit data map(delete : A[FROM : LENGTH])`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Control explicitly creates device mappings with `target enter data` before later target execution or update/exit operations.
- A scoped `target data` region bounds mapping lifetime and tests how nested target regions observe those mappings.
- Mapping teardown is explicit through `target exit data`, often checking `from`, `release`, or `delete` semantics at exit.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<stdio.h>`, `<stdlib.h>`

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.
- Tests pointer/address substitution across host variables and device addresses inside `target data` or `target` regions.

## Risks
- Address-substitution behavior differs between existing mappings and fallback paths; nullification/preservation cases must remain distinct.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compile-generic` | `// RUN: %libomptarget-run-generic 2>&1 \` | `// RUN: | %fcheck-generic`
- Check expectations include: `// CHECK: Success`
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
