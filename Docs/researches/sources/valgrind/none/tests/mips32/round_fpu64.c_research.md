# Research: sources/valgrind/none/tests/mips32/round_fpu64.c

## Purpose

This file tests MIPS32r2-or-newer hard-float conversion instructions that produce 64-bit integer results in FPU64 mode. It validates `cvt.l.*`, `round.l.*`, `trunc.l.*`, `floor.l.*`, and `ceil.l.*` behavior for single and double inputs across all FCSR rounding modes, printing converted `long long` values and masked FCSR state.

## Important APIs/Data Structures

- `MAX_ARR` fixes the input count at 24.
- `flt_round_op_t` enumerates ten long-conversion operations: `CVTLS`, `CVTLD`, `ROUNDLS`, `ROUNDLD`, `TRUNCLS`, `TRUNCLD`, `FLOORLS`, `FLOORLD`, `CEILLS`, and `CEILLD`.
- `round_mode_t` enumerates nearest, zero, plus-infinity, and minus-infinity FCSR modes.
- `fs_f` and `fs_d` are fixed single and double input arrays. The double set includes a large negative value to exercise 64-bit conversion behavior.
- `UNOPsl` and `UNOPdl` execute single-to-long and double-to-long conversion instructions, store the 64-bit FPR result to `fd_l` with `sdc1`, and read FCSR.
- `TEST_FPU64` attempts `cvt.l.s` up front to detect whether the runtime supports the required FPU mode.
- `CLEAR_PRESETBITS_FCSR` masks hardware-dependent NAN2008 and ABS2008 FCSR bits.

## Control Flow

The outermost source is guarded by `__mips_hard_float`; soft-float builds return success with an empty `main`. The substantive implementation is further guarded by `(__mips==32)`, `__mips_isa_rev>=2`, and `__mips_fpr` being `64` or `xx`. In the supported configuration, `main` installs a `SIGILL` handler, probes FPU64 support with `TEST_FPU64`, prints a banner, and calls `FCSRRoundingMode` for every enumerated operation. `FCSRRoundingMode` loops through four FCSR rounding modes and all 24 inputs, executing the selected conversion macro and printing result plus masked FCSR.

## Dependencies

The file includes `<stdio.h>`, `<stdlib.h>`, `<signal.h>`, and `<setjmp.h>`, though `setjmp.h` is not used by the current implementation. It depends on MIPS hard-float, FPU64-capable registers, FPU control register `$31`, `ctc1`, `cfc1`, `sdc1`, and the long-conversion FPU instruction set. Unsupported runtime instruction execution is handled by a `SIGILL` handler that prints a diagnostic and exits successfully.

## Integration Points

This source integrates into the Valgrind MIPS32 test suite as an FPU64-specific regression executable. Its visible contract is stdout, including the unsupported-mode diagnostic from `PERROR`. The preprocessor guards allow the same source to compile in unsupported configurations while producing either no output or the diagnostic rather than a hard build failure.

## Risks

The `flt_round_op_names` initializer is missing a comma between `"floor.l.d"` and `"ceil.l.s"`, which concatenates those string literals and misaligns names for the final enum values. Because stdout may already encode this behavior, changing it would affect expected results. The code relies on `SIGILL` for runtime feature detection after compile-time guards, so environments with unusual signal handling may report differently. FCSR and rounding mode are global FPU state, and any missed reset can contaminate later cases.

## Test/Build Signals

Supported MIPS32 hard-float FPU64 builds print a banner and four rounding-mode sections for each long-conversion operation. Unsupported compile-time configurations either return silently or print `This test is testing mips32r2 instructions in fpu64 mode.` Runtime `SIGILL` during the FPU64 probe also prints that diagnostic and exits with status zero.
