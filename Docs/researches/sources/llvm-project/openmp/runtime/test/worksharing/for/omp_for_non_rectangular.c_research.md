# Research: sources/llvm-project/openmp/runtime/test/worksharing/for/omp_for_non_rectangular.c

## Purpose
This C runtime test belongs to the OpenMP worksharing loop scheduling and collapse behavior area. It covers non-rectangular OpenMP worksharing loop bounds.

## Important APIs/Data Structures
OpenMP clauses/directive keywords exercised: `for`, `collapse`. Important macros: `#define N 10`.

## Control Flow
Entry/helper functions observed: `collapsed`, `test`, `main`. The control path configures an OpenMP worksharing loop, records per-iteration effects or per-thread counts, and returns failure if scheduling, ordering, collapse, or data-sharing semantics differ from expectations. Key OpenMP directives encountered: `#pragma omp for collapse(3)`.

## Dependencies
Macros/configuration in the file include `#define N 10`.

## Integration Points
Integrates with libomp loop dispatch, scheduling, ordered/doacross, and collapse handling. Lit execution is described by `%libomp-compile-and-run`.

## Risks
Because this is concurrent OpenMP code, races in counters, missing barriers, or implementation-dependent scheduling can produce flaky results. Boundary arithmetic is central to this test; signed overflow, off-by-one canonicalization, and rectangularization mistakes are high-risk areas.

## Test/Build Signals
Build/run lines: `%libomp-compile-and-run`. Constraints: `UNSUPPORTED: gcc-4, gcc-5, gcc-6, gcc-7, gcc-8, gcc-9, gcc-10`.
