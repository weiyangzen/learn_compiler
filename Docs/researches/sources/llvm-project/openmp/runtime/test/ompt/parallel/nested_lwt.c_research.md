# Research: sources/llvm-project/openmp/runtime/test/ompt/parallel/nested_lwt.c

## Purpose

Validates nested parallel regions where an intermediate nested region is serialized/lightweight (`num_threads(1)`) before a deeper four-thread team. It checks that OMPT still reports a proper hierarchy for outer, serialized, and inner active regions.

## Important APIs/Data Structures

- `omp_set_nested(1)` enables nested teams.
- Outer `#pragma omp parallel num_threads(4)`, middle `num_threads(1)`, and inner `num_threads(4)` create mixed full and serialized nested regions.
- `print_ids()` and `print_fuzzy_address()` report OMPT ancestry and code locations.
- `OMPT_SIGNAL`/`OMPT_WAIT` coordinate the sixteen inner workers.

## Control Flow

Each outer worker prints its implicit-task ancestry, waits at a barrier, enters a one-thread nested region, prints ancestry again, waits at another barrier, and enters a four-thread nested region. The deepest team prints ancestry through four levels and waits until all expected nested workers have reached the rendezvous. The checks compare normal callback ordering and sorted per-thread ancestry for the lightweight middle level.

## Dependencies

Depends on OMPT-capable libomp, `callback.h`, `<omp.h>`, `<unistd.h>`, and FileCheck. Older GCC versions are marked unsupported.

## Integration Points

This test links nested-team creation, serialized team handling, implicit task callbacks, implicit parallel barriers, and callback helper output. It is a regression point for libomp lightweight team reuse and OMPT parent-frame propagation.

## Risks

Serialized middle regions can blur whether a runtime reports a new parallel region or reuses execution context. The trace also depends on all inner workers arriving before FileCheck-relevant teardown, so synchronization is central to avoiding nondeterministic output.

## Test/Build Signals

The lit runs pass when the outer team size is four, the middle requested team size is one, the deepest team size is four, and task levels show the expected outer-to-inner ancestry with fuzzy return addresses.
