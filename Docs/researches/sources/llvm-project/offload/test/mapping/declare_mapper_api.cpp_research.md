# Research: sources/llvm-project/offload/test/mapping/declare_mapper_api.cpp

## Purpose
This file validates OpenMP target mapping/runtime behavior in `sources/llvm-project/offload/test/mapping/declare_mapper_api.cpp`. The executable entry/control helpers include `__tgt_push_mapper_component, main`. Local data shapes include `MapComponentInfoTy, MapperComponentsTy`.

## Important APIs/Data Structures
- Data structures/classes declared locally: `MapComponentInfoTy`, `MapperComponentsTy`
- Runtime/library APIs observed: `__tgt_mapper_num_components`, `__tgt_push_mapper_component`, `printf`
- Functions/control helpers defined here: `__tgt_push_mapper_component`, `main`

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<cinttypes>`, `<cstdio>`, `<cstdlib>`, `<vector>`

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.

## Risks
- Mapper expansion bugs can mis-handle nested components, arrays, pointer subscripts, or default mapper selection.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compilexx-run-and-check-generic`
- Check expectations include: `// CHECK: num=2`
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
