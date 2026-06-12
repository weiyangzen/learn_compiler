# Research: sources/llvm-project/openmp/tools/multiplex/tests/print/print.c

## Purpose
This lit test verifies the default OMPT multiplex path by loading a first callback-printing tool that in turn loads a second callback-printing tool.

## Important APIs/data structures
The source selects `first-tool.h`, `second-tool.h`, or an OpenMP application based on compile defines. The application uses a two-thread parallel region, `master`, an explicit task, `omp_control_tool`, and `OMPT_SIGNAL`/`OMPT_WAIT`. FileCheck variables track first and second tool identifiers for threads, tasks, and parallel regions.

## Control flow
RUN lines compile the first tool, second tool, and application, then run with `OMP_TOOL_LIBRARIES` set to the first tool and `PRINT_TOOL_LIBRARIES` set to the second. Runtime output is sorted by thread id and checked. The task invokes `omp_control_tool`, causing both tools to print the active task and parallel ancestry through OMPT query APIs.

## Dependencies
It depends on lit substitutions from `lit.cfg`, `first-tool.h`, `second-tool.h`, `ompt-signal.h`, `omp.h`, FileCheck, and the OpenMP runtime's OMPT callback support.

## Integration points
The test directly exercises the default data-pair allocation, lookup remapping, event forwarding, and finalization behavior in `ompt-multiplex.h`.

## Risks
The expected output is callback-order and runtime-behavior sensitive. GCC is marked unsupported because the expected master/masked event behavior is not produced there.

## Test/build signals
Checks reject callback registration failures, require two runtime shutdown lines, and validate parallel, implicit task, masked, task create/schedule, barrier, control-tool, and thread lifecycle events for both tools.
