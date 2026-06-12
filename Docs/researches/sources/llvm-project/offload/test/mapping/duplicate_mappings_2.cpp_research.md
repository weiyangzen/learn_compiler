# Research: sources/llvm-project/offload/test/mapping/duplicate_mappings_2.cpp

## Purpose
This file validates user-declared mapper expansion and nested member mapping in `sources/llvm-project/offload/test/mapping/duplicate_mappings_2.cpp`. It exercises 3 OpenMP directive(s), with the main surface around `#pragma omp declare mapper(Inner i) map(i, i.data[0 : 10])`. The executable entry/control helpers include `main`. Local data shapes include `Inner, Outer`.

## Important APIs/Data Structures
- Data structures/classes declared locally: `Inner`, `Outer`
- Runtime/library APIs observed: `assert`
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp declare mapper(Inner i) map(i, i.data[0 : 10])`; `#pragma omp declare mapper(Outer o) map(o, o.i)`; `#pragma omp target map(tofrom : o)`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Mapper declarations are resolved before the target construct, and their expanded component maps determine the runtime mapping table entries.
- Assertions are used as hard control-flow guards for expected values or runtime status.

## Dependencies
- Includes: `<assert.h>`

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Connects Clang OpenMP mapper lowering with runtime map entry ordering and component expansion.

## Risks
- Map entry ordering is fragile: changes in clause lowering can silently reorder overlapping pointer, pointee, mapper, or present entries.
- Mapper expansion bugs can mis-handle nested components, arrays, pointer subscripts, or default mapper selection.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compilexx-generic -Wno-openmp-mapping && %libomptarget-run-generic`
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
