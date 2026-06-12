# Research: sources/llvm-project/openmp/tools/archer/tests/task/omp_task_depend_all.c

## Purpose

test Archer/libomp handling of OpenMP 5.x `omp_all_memory` task dependencies, including emulated compiler codegen forms.

## Important APIs and Data Structures

OpenMP tasks with `depend`, `ompx_all_memory`, atomic checker counters, internal `__kmpc_omp_task_with_deps()` declarations, custom dependency records, `ARCHER_OPTIONS=all_memory=1`, and FileCheck prefixes. Declared functions/classes/tests include `thunk_m`, `thunk_s`, `__kmpc_global_thread_num`, `__kmpc_omp_task_with_deps`, `main`. OpenMP pragmas include `omp atomic capture`, `omp atomic read`, `omp atomic`, `omp atomic capture`, `omp atomic read`, `omp atomic`, `omp parallel`, `omp single nowait`, `omp task depend(in : i1, i2)`, `omp atomic capture`, `omp atomic read`, `omp atomic`, `omp atomic`, `omp task depend(in : i1, i2)`, `omp atomic capture`, `omp atomic read`.

## Control Flow

The program builds a task dependency graph mixing normal dependencies, inoutset/mutex/all-memory dependencies, and direct runtime calls. It checks concurrency bounds with atomics and expects race-free output both with and without all-memory reporting enabled.

## Dependencies

Includes: `<omp.h>`, `<stdio.h>`, `<windows.h>`, `<unistd.h>`. Defines/macros: `mysleep`, `mysleep`, `DELAY`, `DEP_ALL_MEM`, `TIED`.

## Integration Points

Part of the Archer lit test suite and run through `%libarcher-*` substitutions.

## Risks

Compiler OpenMP-version support and runtime OMPT/TSan behavior are the sensitive points for this test.

## Test and Build Signals

RUN directives: `RUN: %libarcher-compile && env ARCHER_OPTIONS="all_memory=1" \`; `RUN:   %libarcher-run | FileCheck %s --check-prefix=ENV` Feature/expectation directives: `REQUIRES: tsan`; `UNSUPPORTED: gcc` FileCheck signals include `NOENV-NOT: ThreadSanitizer: data race`; `NOENV-NOT: ThreadSanitizer: reported`; `NOENV: omp_all_memory`; `NOENV-NOT: ThreadSanitizer: data race`; `NOENV-NOT: ThreadSanitizer: reported`; ...
