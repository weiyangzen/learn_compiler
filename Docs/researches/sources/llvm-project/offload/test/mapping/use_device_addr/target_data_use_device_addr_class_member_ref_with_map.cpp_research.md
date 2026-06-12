# Research: sources/llvm-project/offload/test/mapping/use_device_addr/target_data_use_device_addr_class_member_ref_with_map.cpp

## Purpose
This file validates OpenMP `use_device_addr` address substitution semantics in `sources/llvm-project/offload/test/mapping/use_device_addr/target_data_use_device_addr_class_member_ref_with_map.cpp`. It exercises 2 OpenMP directive(s), with the main surface around `#pragma omp target data map(to : m, d)`. The executable entry/control helpers include `f6, main`. Local data shapes include `ST, member`.

## Important APIs/Data Structures
- Data structures/classes declared locally: `ST`, `member`
- Runtime/library APIs observed: `omp_get_default_device`, `omp_get_mapped_ptr`, `printf`
- Functions/control helpers defined here: `f6`, `main`
- OpenMP directives/clauses under test include `#pragma omp target data map(to : m, d)`; `#pragma omp target data map(m, d) use_device_addr(d)`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- A scoped `target data` region bounds mapping lifetime and tests how nested target regions observe those mappings.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<omp.h>`, `<stdio.h>`
- Depends on OpenMP runtime declarations from `omp.h` and libomptarget device runtime behavior.

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.
- Tests pointer/address substitution across host variables and device addresses inside `target data` or `target` regions.

## Risks
- Address-substitution behavior differs between existing mappings and fallback paths; nullification/preservation cases must remain distinct.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compilexx-run-and-check-generic`
- Check expectations include: `printf("%d\n", mapped_ptr != NULL); // CHECK: 1` | `// FIXME: Clang is mapping class member references using:` | `// EXPECTED: 1` | `// CHECK-NEXT: 0`
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
