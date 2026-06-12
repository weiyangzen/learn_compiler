# Research: sources/llvm-project/openmp/tools/multiplex/tests/custom_data_storage/custom_data_storage.c

## Purpose
This lit test verifies multiplexing when the first tool supplies custom OMPT data storage accessors instead of the header's default data-pair logic. It builds the same source as two tool shared libraries and as an OpenMP application.

## Important APIs/data structures
The file selects `first-tool.h` with `FIRST_TOOL`, `second-tool.h` with `SECOND_TOOL`, or the test application otherwise. The application uses `omp_control_tool`, a two-thread parallel region, a `master` region, an explicit task, and `OMPT_SIGNAL`/`OMPT_WAIT` helpers. FileCheck variables capture separate first-tool and second-tool thread, task, and parallel identifiers.

## Control flow
The RUN lines compile first and second tools, compile the application, run with `OMP_TOOL_LIBRARIES` pointing at the first tool and `CUSTOM_DATA_STORAGE_TOOL_LIBRARIES` pointing at the second, then sort output by thread id before FileCheck. At runtime the explicit task calls `omp_control_tool`, which triggers both tools to print current task and parallel ancestry.

## Dependencies
The test depends on `%libomp-tool`, `%libomp-compile`, `%libomp-run`, FileCheck, `first-tool.h`, `second-tool.h`, `ompt-signal.h`, `omp.h`, and the callback-printing helper included by the tool headers.

## Integration points
It exercises the custom getter/delete macro hooks in `ompt-multiplex.h` and validates that both own and nested tools observe independent OMPT data values through callback and runtime query paths.

## Risks
The test is sensitive to callback ordering, OpenMP scheduling, and runtime support for `master` OMPT events. It explicitly marks GCC unsupported because that path lacks the expected master event.

## Test/build signals
The first FileCheck condition rejects failed callback registration. Subsequent checks require runtime shutdown from both tools and matching thread, task, parallel, barrier, scheduling, and control-tool output for both first and second tools.
