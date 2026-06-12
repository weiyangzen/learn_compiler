# Research: sources/valgrind/memcheck/tests/amd64/more_x87_fp.c

## Purpose
This amd64 floating-point test broadens x87 coverage for arithmetic, comparisons, conversions, constants, environment save/restore, BCD conversion, and conditional moves.

## Important APIs/Data Structures
Important functions include `test_fops`, `test_fcmp`, `test_fcvt`, `test_fconst`, `test_fbcd`, `test_fenv`, `test_fcmov`, and `test_floats`. It defines condition-code masks and packed x87 environment structs.

## Control Flow
`main` calls `test_floats`, which runs arithmetic and transcendental operations over selected inputs, tests `fcomi` flags, conversion and rounding modes, and x87 constants. Additional helper functions exist for broader x87 environment coverage.

## Dependencies
It depends on `<math.h>`, x87 inline assembly, `-lm`, and Makefile flags `-O -ffast-math -mfpmath=387 -mfancy-math-387`. The Makefile excludes clang for this test.

## Integration Points
Built as `more_x87_fp` in the amd64 directory where supported. It targets VEX x87 instruction translation and Memcheck execution correctness.

## Risks
Compiler and libm choices affect whether operations become inline x87 or library calls. Floating formatting and low-level x87 precision can vary.

## Test/Build Signals
Expected stdout contains deterministic printed arithmetic, comparison, conversion, and constant results for the supported toolchain.
