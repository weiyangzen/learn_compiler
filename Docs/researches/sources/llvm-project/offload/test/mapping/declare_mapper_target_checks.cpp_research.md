# Research: sources/llvm-project/offload/test/mapping/declare_mapper_target_checks.cpp

## Purpose
This file validates user-declared mapper expansion and nested member mapping, `present` map modifier behavior in `sources/llvm-project/offload/test/mapping/declare_mapper_target_checks.cpp`. It exercises 4 OpenMP directive(s), with the main surface around `#pragma omp declare mapper(TY2 t) map(to : t.i1) map(from : t.i3)`. The executable entry/control helpers include `main, testType, testTypeNested, testTypeNestedPtr`. Local data shapes include `TY1, TY2, TY3, TY4`.

## Important APIs/Data Structures
- Data structures/classes declared locally: `TY1`, `TY2`, `TY3`, `TY4`
- Runtime/library APIs observed: `omp_get_default_device`, `omp_target_is_present`, `printf`
- Functions/control helpers defined here: `main`, `testType`, `testTypeNested`, `testTypeNestedPtr`
- OpenMP directives/clauses under test include `#pragma omp declare mapper(TY2 t) map(to : t.i1) map(from : t.i3)`; `#pragma omp target map(tofrom : t1, t2, t3)`; `#pragma omp target map(tofrom : t1[0 : 2], t2[0 : 3], t3[0 : 4])`; `#pragma omp target map(tofrom : t1, t2, t3)`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Mapper declarations are resolved before the target construct, and their expanded component maps determine the runtime mapping table entries.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<omp.h>`, `<stdio.h>`
- Depends on OpenMP runtime declarations from `omp.h` and libomptarget device runtime behavior.

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Connects Clang OpenMP mapper lowering with runtime map entry ordering and component expansion.
- Calls OpenMP target runtime APIs directly, linking source expectations to `libomp`/`libomptarget` API contracts.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.
- Exercises the runtime error/reporting path for present-table lookups and absent mappings.

## Risks
- Mapper expansion bugs can mis-handle nested components, arrays, pointer subscripts, or default mapper selection.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compilexx-run-and-check-generic`
- Check expectations include: `// CHECK: present check for TY1: t1 0, t2 0, t3 0, expected 3x 0` | `// CHECK: present check for TY2: t1 0, t2 0, t3 0, expected 3x 0` | `// CHECK: present check for TY3-ptr: t1 0, t2 0, t3 0, expected 3x 0` | `// CHECK: present check for TY3: t1 0, t2 0, t3 0, expected 3x 0` | `// CHECK: present check for TY4-ptr: t1 0, t2 0, t3 0, expected 3x 0` plus 1 more
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
