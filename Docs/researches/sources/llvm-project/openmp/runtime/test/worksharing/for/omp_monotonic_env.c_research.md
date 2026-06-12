# Research: sources/llvm-project/openmp/runtime/test/worksharing/for/omp_monotonic_env.c

## Purpose

check OpenMP 5.0 `OMP_SCHEDULE` parsing for `monotonic:` and `nonmonotonic:` modifiers.

## Important APIs and Data Structures

`omp_get_schedule()`, `omp_sched_t` modifier masks, `strcmp()`, and RUN lines that set `OMP_SCHEDULE` to monotonic/nonmonotonic dynamic, guided, and static variants. Declared functions/classes/tests include `sched_has_modifiers`, `check_schedule`, `is_monotonic`, `main`.

## Control Flow

The program reads the expected modifier, base schedule, and chunk from argv, obtains the current runtime schedule, checks modifier bits with `sched_has_modifiers()`, and validates the base schedule plus chunk.

## Dependencies

Includes: `<stdio.h>`, `<string.h>`, `<omp.h>`.

## Integration Points

This is a libomp runtime lit test using `%libomp-compile` or `%libomp-compile-and-run` substitutions and the shared `omp_testsuite.h` harness.

## Risks

Modifier bits are encoded in `omp_sched_t`; tests must mask them before comparing the base schedule. Nonmonotonic parsing has fallback behavior noted in the source comments.

## Test and Build Signals

RUN directives: `RUN: %libomp-compile`; `RUN: env OMP_SCHEDULE=monotonic:dynamic,50 %libomp-run monotonic dynamic 50`; `RUN: env OMP_SCHEDULE=monotonic:guided,51 %libomp-run monotonic guided 51`; `RUN: env OMP_SCHEDULE=monotonic:static,52 %libomp-run monotonic static 52`; `RUN: env OMP_SCHEDULE=nonmonotonic:dynamic,53 %libomp-run nonmonotonic dynamic 53`; `RUN: env OMP_SCHEDULE=nonmonotonic:guided,54 %libomp-run nonmonotonic guided 54`
