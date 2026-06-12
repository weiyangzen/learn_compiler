# Research: sources/valgrind/none/tests/mips32/change_fp_mode.c

## Purpose
This file tests MIPS floating-point register mode reporting and switching through Linux `prctl`. It compares kernel-reported FP mode with behavior detected by direct FPU register operations.

## Important APIs/Data Structures
- `get_fp_mode` writes and reads FPU registers with `ldc1`, `mtc1`, and `sdc1` to infer whether FR=1 mode is active.
- `fatal_error` prints to stderr and exits with status 1.
- `test` reads `PR_GET_FP_MODE`, calls `get_fp_mode`, prints both values, and validates consistency.
- R6-specific checks exercise FRE mode (`PR_SET_FP_MODE, 3`) and odd/even FPU register aliasing.

## Control Flow
On hard-float builds, `main` runs `test`, optionally changes mode if the process starts in FP64/FR=1 mode, runs extra R6 FRE odd/even register checks, retests after mode changes, restores FP64 mode, and retests. On non-R6 hard-float builds, it switches from FP64 to FP32 and back. On non-hard-float builds, `main` returns immediately.

## Dependencies
The file depends on `<elf.h>`, `<stdio.h>`, `<stdlib.h>`, `<sys/prctl.h>`, Linux `PR_GET_FP_MODE`/`PR_SET_FP_MODE`, MIPS hard-float support, and MIPS FPU inline assembly. It defines missing `PR_*_FP_MODE` constants locally.

## Integration Points
`Makefile.am` builds `change_fp_mode` and distributes `change_fp_mode.vgtest` with default, fpu32, and R6 expected stdout fixtures. It validates Valgrind's handling of MIPS FP mode transitions and register view changes.

## Risks
The test is highly kernel-, ABI-, and CPU-mode-dependent. `prctl` may be unavailable or rejected, hard-float guards can turn the test into a no-op, and R6 allows a special reported value of `3` with detected FR behavior `0`. Inline assembly assumes precise odd/even FPU register semantics.

## Test/Build Signals
Passing output includes `fr_prctl`/`fr_detected` lines and, for R6 FRE cases, `OK` lines for odd/even register checks. Failures indicate unsupported `prctl`, Valgrind FP-mode state drift, or incorrect FPU register alias modeling.
