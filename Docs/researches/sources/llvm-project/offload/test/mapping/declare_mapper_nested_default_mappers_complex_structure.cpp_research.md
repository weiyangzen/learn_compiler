# Research: sources/llvm-project/offload/test/mapping/declare_mapper_nested_default_mappers_complex_structure.cpp

## Purpose
This file validates user-declared mapper expansion and nested member mapping in `sources/llvm-project/offload/test/mapping/declare_mapper_nested_default_mappers_complex_structure.cpp`. It exercises 5 OpenMP directive(s), with the main surface around `#pragma omp declare mapper(MyObjectB obj) map(obj, obj.arr[ : obj.len])`. The executable entry/control helpers include `foo, main, show`. Local data shapes include `MyObjectA, MyObjectB, MyObjectC`.

## Important APIs/Data Structures
- Data structures/classes declared locally: `MyObjectA`, `MyObjectB`, `MyObjectC`
- Runtime/library APIs observed: `assert`, `printf`
- Functions/control helpers defined here: `foo`, `main`, `show`
- OpenMP directives/clauses under test include `#pragma omp declare mapper(MyObjectB obj) map(obj, obj.arr[ : obj.len])`; `#pragma omp declare mapper(MyObjectC obj) map(obj, obj.arr[ : obj.len])`; `#pragma omp target enter data map(to : outer[ : N])`; `#pragma omp target teams distribute parallel for`; `#pragma omp target exit data map(from : outer[ : N])`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Control explicitly creates device mappings with `target enter data` before later target execution or update/exit operations.
- Mapping teardown is explicit through `target exit data`, often checking `from`, `release`, or `delete` semantics at exit.
- Device-side work is parallelized with teams/distribute/parallel-for constructs, making mapping correctness observable across many elements.
- Mapper declarations are resolved before the target construct, and their expanded component maps determine the runtime mapping table entries.
- Assertions are used as hard control-flow guards for expected values or runtime status.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<assert.h>`, `<omp.h>`, `<stdio.h>`, `<stdlib.h>`
- Depends on OpenMP runtime declarations from `omp.h` and libomptarget device runtime behavior.
- CUDA-oriented compilation path is part of the test surface when selected by lit substitutions.

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Connects Clang OpenMP mapper lowering with runtime map entry ordering and component expansion.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.

## Risks
- Mapper expansion bugs can mis-handle nested components, arrays, pointer subscripts, or default mapper selection.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compilexx-run-and-check-aarch64-unknown-linux-gnu` | `// RUN: %libomptarget-compilexx-run-and-check-powerpc64-ibm-linux-gnu` | `// RUN: %libomptarget-compilexx-run-and-check-powerpc64le-ibm-linux-gnu` | `// RUN: %libomptarget-compilexx-run-and-check-x86_64-unknown-linux-gnu` plus 1 more
- Check expectations include: `// CHECK: outer[0].arr[0].arr[0].data1 = 11.` | `// CHECK: outer[0].arr[0].arr[0].data2 = 22.` | `// CHECK: outer[0].arr[0].arr[1].data1 = 11.` | `// CHECK: outer[0].arr[0].arr[1].data2 = 22.` | `// CHECK: outer[0].arr[1].arr[0].data1 = 11.` plus 11 more
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
