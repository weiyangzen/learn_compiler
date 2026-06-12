# Research: sources/llvm-project/offload/test/mapping/chained_containing_structs_2.cc

## Purpose
This file validates OpenMP target mapping/runtime behavior in `sources/llvm-project/offload/test/mapping/chained_containing_structs_2.cc`. It exercises 1 OpenMP directive(s), with the main surface around `#pragma omp target map(to: v->s1, v->s2, *v->s1, v->s1->r1, *v->s2, v->s2->r0)`. The executable entry/control helpers include `main`. Local data shapes include `R, S, T`.

## Important APIs/Data Structures
- Data structures/classes declared locally: `R`, `S`, `T`
- Runtime/library APIs observed: `free`, `malloc`, `printf`
- Functions/control helpers defined here: `main`
- OpenMP directives/clauses under test include `#pragma omp target map(to: v->s1, v->s2, *v->s1, v->s1->r1, *v->s2, v->s2->r0)`.

## Control Flow
- Execution is driven from `main`, which sets up host data, enters one or more target/data regions, then checks host-visible results.
- The final observable path prints/checks sentinel values that FileCheck matches in the lit run.
- Directive order in source is significant: `#pragma omp target map(to: v->s1, v->s2, *v->s1, v->s1->r1, *v->s2, v->s2->r0)`

## Dependencies
- Includes: `<cstdlib>`, `<cstdio>`, `<cassert>`

## Integration Points
- Integrates with libomptarget mapping-table logic: host-to-device association, reference counts, attachment, and copy direction handling.
- Lit/FileCheck output is part of the integration contract, so runtime diagnostic wording or checked sentinel values matter.

## Risks
- The main risk is that target offload fallback, device availability, or runtime diagnostic changes can make the test pass without exercising the intended device path.

## Test/Build Signals
- Lit RUN lines: `// RUN: %libomptarget-compilexx-run-and-check-generic`
- Check expectations include: `printf ("%d\n", v->s1->r1->d); // CHECK: 3` | `printf ("%d\n", v->s1->r1->e); // CHECK: 5` | `printf ("%d\n", v->s1->r2->d); // CHECK: 7` | `printf ("%d\n", v->s1->r2->f); // CHECK: 9` | `printf ("%d\n", v->s2->r0->e); // CHECK: 11`
- Build signal is the `%libomptarget-compile*` lit substitution, so this belongs to the LLVM offload runtime test suite rather than a standalone unit test.
- Some validation is compile-only, emphasizing frontend/lowering acceptance over runtime result checking.
