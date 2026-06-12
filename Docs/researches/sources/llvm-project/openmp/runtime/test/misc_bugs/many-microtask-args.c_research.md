# Research: sources/llvm-project/openmp/runtime/test/misc_bugs/many-microtask-args.c

## Purpose
This regression test checks outlining and call ABI handling for a parallel microtask with many firstprivate arguments. The source comments also state: This test fails on Arm64EC as __kmp_invoke_microtask doesn't support more than 16 arguments on that target.

## Important APIs/Data Structures
- Includes/declarations: `stdio.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: none extracted by name.
- OpenMP directives used: `  #pragma omp parallel for firstprivate(i1, i2, i3, i4, i5, i6, i7, i8, i9, i10, i11, i12, i13, i14, i15, i16) reduction(+:r)`.
- Local helpers, macros, or test entry points: `main`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `main`. The OpenMP regions/directives that drive the behavior are `  #pragma omp parallel for firstprivate(i1, i2, i3, i4, i5, i6, i7, i8, i9, i10, i11, i12, i13, i14, i15, i16) reduction(+:r)`.

## Dependencies
Header dependencies visible from the source are `stdio.h`. Expected-failure markings are declared in-source: // XFAIL: arm64ec. Important environment/configuration symbols referenced include `RUN`, `XFAIL`.

## Integration Points
The file integrates with LLVM lit through 1 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source.

## Risks
- Direct libomp ABI or KMP extension usage can break when internal entry-point signatures or extension semantics change.

## Test/Build Signals
- RUN: // RUN: %libomp-compile-and-run
- XFAIL: // XFAIL: arm64ec
