# Research: sources/valgrind/none/tests/mips32/round.c

## Purpose

This file validates MIPS hard-float conversion and rounding behavior for word-sized integer results and single/double floating-point conversions. It prints both converted values and FCSR state so Valgrind can compare arithmetic results and floating-point status flags across directed rounding instructions and FCSR-selected rounding modes.

## Important APIs/Data Structures

- `flt_dir_op_t` enumerates directed conversion instructions: `ceil.w.s`, `ceil.w.d`, `floor.w.s`, `floor.w.d`, `round.w.s`, `round.w.d`, `trunc.w.s`, and `trunc.w.d`.
- `flt_round_op_t` enumerates FCSR-rounding conversion instructions: `cvt.d.s`, `cvt.d.w`, `cvt.s.d`, `cvt.s.w`, `cvt.w.s`, and `cvt.w.d`.
- `round_mode_t` enumerates FCSR rounding modes: nearest, zero, plus infinity, and minus infinity.
- `fs_d`, `fs_f`, and `fs_w` provide 24 fixed test inputs covering zero, integer values, fractional values, negatives, large values, and boundary-looking bit patterns.
- `CLEAR_PRESETBITS_FCSR` masks NAN2008 and ABS2008 bits from FCSR output because hardware presets can differ by platform.
- `UNOP*` macros execute one FPU conversion instruction, retrieve the destination through FPR or `mfc1`, and read FCSR with `cfc1`.

## Control Flow

The entire implementation is compiled only under `__mips_hard_float`; otherwise `main` returns immediately. The hard-float `main` first iterates all directed rounding opcodes through `directedRoundingMode`, which clears FCC bits, sets rounding mode to nearest, executes the selected instruction for each input, and prints result plus masked FCSR. It then iterates all FCSR-dependent conversion opcodes through `FCSRRoundingMode`, running every opcode under each of the four rounding modes and every input value.

## Dependencies

The file includes `<stdio.h>` and depends on MIPS hard-float support, FPU control register `$31`, FPR transfer instructions `mfc1` and `mtc1`, and FPU conversion mnemonics. It uses inline assembly to issue `ctc1`, `cfc1`, and the specific conversion instructions, with `$f0`, `$f1`, and `$t0` as scratch resources in some macros.

## Integration Points

This is a stdout-driven Valgrind MIPS32 FPU regression test. The important integration surface is stable text output for each opcode/input/rounding-mode combination. The FCSR masking macro is an explicit integration accommodation for platform differences that should not affect Valgrind semantic comparisons.

## Risks

FCSR state is global FPU state; missing a `set_rounding_mode` or `clear_fcc` call can leak state between test cases. The file assumes the compiler honors the inline assembly constraints for FPR operands and does not reorder across volatile assembly in a way that changes FCSR reads. The literal `roundig mode` typo is part of stdout and may be expected by baseline files. Some inputs can set exception flags, so expected outputs are sensitive to exact MIPS floating-point semantics.

## Test/Build Signals

On hard-float MIPS builds, the program prints two major banners followed by conversion results and masked FCSR values. On non-hard-float builds, it compiles to an empty-success `main`. Compile failures typically point to a soft-float target, unsupported FPU instructions, or incompatible inline assembly handling.
