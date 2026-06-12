# Research: sources/llvm-project/openmp/libompd/test/openmp_examples/ompd_icvs.c

## Purpose
This example program provides an executable OpenMP scenario for libompd tests, focused on nested parallel regions, team sizes, active levels, and ICV visibility. It is used under lit/GDB to create predictable runtime state that the OMPD plugin can inspect.

## Important APIs/Data Structures
- OpenMP pragmas present: `parallel; parallel; single; barrier; parallel; single; barrier; single`.
- OpenMP runtime calls: `omp_get_num_threads, omp_set_dynamic, omp_set_max_active_levels, omp_set_num_threads`.
- OMPD test hooks: `none in C source; GDB command file drives inspection`.
- The included `ompt_plugin.h` helper, when present, captures thread, parallel, and task data before breaking for debugger inspection.

## Control Flow
The lit command compiles the program with OpenMP and debug info, then either runs it through `%gdb-run`/`%gdb-test` or the combined `%gdb-compile-and-run` substitution. The program enters the configured OpenMP regions, optionally adjusts ICVs such as thread count, schedule, dynamic mode, or max active levels, and calls `ompd_tool_test` or stops at command-file breakpoints so GDB can query OMPD state.

## Dependencies
The example depends on `omp.h`, the lit substitutions in `libompd/test/lit.cfg`, FileCheck, the libompd GDB Python plugin, and the OMPT helper plugin for examples that include `ompt_plugin.h`. Environment variables in RUN lines, such as `OMP_SCHEDULE`, shape the runtime state under test.

## Integration Points
This file feeds integration-level OMPD commands rather than isolated API wrappers. Its output and debugger stops are consumed by FileCheck checks next to the source or by companion `.cmd` files in `openmp_examples`.

## Risks
Scheduling and thread counts can vary when runtime configuration or host resources differ. Breakpoint line numbers in companion command files must track source edits. Tests that inspect nested teams, task frames, or backtraces are sensitive to compiler debug info quality and libomp internal layout changes.

## Test/Build Signals
RUN directives: `RUN: %gdb-compile 2>&1 | tee %t.compile`, `RUN: env OMP_SCHEDULE=dynamic,2 %gdb-test -x %S/ompd_icvs.cmd %t 2>&1 | tee`.
FileCheck expectations include: `CK: Loaded OMPD lib successfully!`, `CK: run-sched-var                   task                       dynamic,2`, `CK: levels-var                      parallel                   2`, `CK: active-levels-var               parallel                   2`, `CK: team-size-var                   parallel                   5`, `CK: levels-var                      parallel                   2`.
