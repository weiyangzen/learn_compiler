# Research: sources/valgrind/none/tests/mips32/test_fcsr.c

## Purpose
This file is a focused Valgrind none-tool regression test for MIPS32 floating-point control/status register behavior. When compiled with `__mips_hard_float`, it executes `round.w.d` on two double-precision inputs and prints the resulting FCSR values after clearing platform-preset `NAN2008` and `ABS2008` bits. On soft-float builds, the test becomes a no-op `main` that returns success.

## Important APIs/Data Structures
- `FCSR_NAN2008`, `FCSR_ABS2008`, `FLAGS_RM_MASK`, and `CLEAR_PRESETBITS_FCSR(fcsr)` normalize FCSR output so hardware-dependent preset bits do not destabilize stdout comparisons.
- `in[]` stores two 64-bit double bit patterns: one non-integral value and one exact `1.0`.
- `out[]` receives two raw FCSR snapshots from inline assembly.
- The inline assembly uses MIPS FPU control instructions `cfc1` and `ctc1`, double load `ldc1`, conversion `round.w.d`, and integer store `sw`.

## Control Flow
`main` saves the incoming FCSR in `$a1`, loads the first double into `$f0`, clears FCSR, rounds it to a word, reads FCSR into `$a2`, and stores that status to `out[0]`. It repeats the same sequence for the second double and stores `out[1]`. Before returning, it restores the original FCSR via `ctc1 $a1, $31`, then prints both normalized status words.

## Dependencies
The test depends on `<stdio.h>`, GCC-style inline assembly, MIPS hard-float compiler definitions, and the MIPS FPU register/control-register model. It is expected to be run by the Valgrind test harness with the matching `test_fcsr.vgtest` and `test_fcsr.stdout.exp` files in the same test directory.

## Integration Points
The observable contract is the single stdout line beginning `FCSR::1:`. The MIPS32 test build must compile this source only for a target where the assembler accepts MIPS FPU instructions; the fallback keeps non-hard-float configurations buildable. It validates Valgrind's FCSR exception/status emulation for MIPS floating-point rounding.

## Risks
The test is intentionally architecture-specific and will fail to assemble on non-MIPS or soft-float configurations if the preprocessor guard is bypassed. Endianness and FPU mode can affect raw loaded values, but the expected output strategy relies on fixed bit-pattern loads and FCSR masking. Clobber lists must remain accurate because register corruption would change either the saved FCSR or the output array.

## Test/Build Signals
A passing run prints stable masked FCSR values matching `test_fcsr.stdout.exp`. The soft-float path has no output and only signals build/run success by returning zero. Useful failure signals include assembler errors for `ldc1`/`round.w.d`, mismatched FCSR hex values, or failure to restore FCSR for subsequent tests.
