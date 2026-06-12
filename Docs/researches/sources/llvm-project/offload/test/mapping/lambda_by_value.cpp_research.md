# Research: sources/llvm-project/offload/test/mapping/lambda_by_value.cpp

## Purpose
This file validates OpenMP target mapping/runtime behavior in `sources/llvm-project/offload/test/mapping/lambda_by_value.cpp`. It exercises 4 OpenMP directive(s), with the main surface around `#pragma omp begin declare target`. The executable entry/control helpers include `main`.

## Important APIs/Data Structures
- Runtime/library APIs observed: `printf`
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp begin declare target`; `#pragma omp end declare target`; `#pragma omp target firstprivate(xp)`; `#pragma omp target update from(a, b, c, d, e, f, g)`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- Host/device synchronization is made explicit through `target update`, so stale-copy and direction bugs are visible.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.

## Dependencies
- Includes: `<stdint.h>`, `<stdio.h>`

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.

## Risks
- The main risk is that target offload fallback, device availability, or runtime diagnostic changes can make the test pass without exercising the intended device path.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compileopt-generic -fno-exceptions` | `// RUN: %libomptarget-run-generic 2>&1 | %fcheck-generic`
- Check expectations include: `// CHECK: before: [[V1:111]] [[V2:222]] [[PX:0x[^ ]+]] [[PY:0x[^ ]+]]` | `// CHECK: lambda: [[V1]] [[V2]] [[PX_TGT:0x[^ ]+]] 0x{{.*}}` | `// CHECK: tgt : [[V2]] [[PX_TGT]] 1` | `// CHECK: out : [[V2]] [[V2]] [[PX]] [[PY]]`
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
