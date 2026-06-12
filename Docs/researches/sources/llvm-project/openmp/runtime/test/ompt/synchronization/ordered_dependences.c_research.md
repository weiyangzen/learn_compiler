# Research: sources/llvm-project/openmp/runtime/test/ompt/synchronization/ordered_dependences.c

## Purpose

Tests OMPT dependence reporting for OpenMP ordered dependences in a two-dimensional ordered loop. It validates source and sink dependence records associated with loop iterations.

## Important APIs/Data Structures

- `#pragma omp parallel num_threads(2)` and `#pragma omp for ordered(2) schedule(static)` create the ordered loop.
- `#pragma omp ordered depend(sink: ...)` and `depend(source)` emit ordered-dependence metadata.
- The common callback tool reports `ompt_event_loop_static_begin` and `ompt_event_dependences`.

## Control Flow

The loop iterates over a 2x2 space, prints coordinates, waits on north/west ordered sinks where present, updates array values, and emits source dependences. FileCheck expects dependence arrays with source and sink types for master and worker implicit tasks, allowing DAG order for the final iteration.

## Dependencies

Requires OMPT, C99 compilation via `%libomp-c99-compile-and-run`, `callback.h`, `<omp.h>`, `%sort-threads`, and compiler support newer than the unsupported GCC versions.

## Integration Points

Connects ordered worksharing callbacks with the OMPT dependences callback, ensuring tools can observe doacross-style dependencies.

## Risks

Dependence order for the last iteration can vary, and the test uses DAG checks there. Compiler codegen for ordered dependences is version-sensitive.

## Test/Build Signals

Passing output includes static loop begin events for both threads and dependence records with expected `ompt_dependence_type_source` and `ompt_dependence_type_sink` entries.
