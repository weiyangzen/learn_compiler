# Research: sources/llvm-project/offload/test/mapping/declare_mapper_target_update.cpp

## Purpose
This file validates user-declared mapper expansion and nested member mapping in `sources/llvm-project/offload/test/mapping/declare_mapper_target_update.cpp`. It exercises 8 OpenMP directive(s), with the main surface around `#pragma omp declare mapper(id : C s) map(s.a[0 : NUM])`. The executable entry/control helpers include `main`. Local data shapes include `C`.

## Important APIs/Data Structures
- Data structures/classes declared locally: `C`
- Runtime/library APIs observed: `malloc`, `printf`
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp declare mapper(id : C s) map(s.a[0 : NUM])`; `#pragma omp target enter data map(mapper(id), alloc : c)`; `#pragma omp target teams distribute parallel for`; `#pragma omp target update from(mapper(id) : c)`; `#pragma omp target update to(mapper(id) : c)` and 3 additional directive(s).

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Control explicitly creates device mappings with `target enter data` before later target execution or update/exit operations.
- Host/device synchronization is made explicit through `target update`, so stale-copy and direction bugs are visible.
- Mapping teardown is explicit through `target exit data`, often checking `from`, `release`, or `delete` semantics at exit.
- Device-side work is parallelized with teams/distribute/parallel-for constructs, making mapping correctness observable across many elements.
- Mapper declarations are resolved before the target construct, and their expanded component maps determine the runtime mapping table entries.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<cstdio>`, `<cstdlib>`

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Connects Clang OpenMP mapper lowering with runtime map entry ordering and component expansion.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.

## Risks
- Mapper expansion bugs can mis-handle nested components, arrays, pointer subscripts, or default mapper selection.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compile-run-and-check-generic`
- Check expectations include: `// CHECK: Sum (after first update from) = 0` | `// CHECK: Sum (after update to) = 1024` | `// CHECK: Sum (after second update from) = 2048`
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
