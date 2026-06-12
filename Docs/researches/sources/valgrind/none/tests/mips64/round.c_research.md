# Research: sources/valgrind/none/tests/mips64/round.c

## Purpose

`round.c` validates MIPS hard-float conversion and rounding instructions under Valgrind. It covers directed conversion instructions such as `ceil`, `floor`, `round`, and `trunc`, then covers conversion instructions whose behavior depends on the FCSR rounding mode.

The test is active only under `__mips_hard_float`; without hard-float support, `main()` returns without emitting the rounding coverage.

## Important APIs/Data Structures

- `directedRoundingMode(flt_dir_op_t op)` iterates over floating input arrays and dispatches one directed conversion instruction per enum value.
- `FCSRRoundingMode(flt_round_op_t op1)` iterates over four rounding modes and input arrays, then dispatches one FCSR-sensitive conversion instruction per enum value.
- `FCSR_NAN2008`, `FCSR_ABS2008`, `FLAGS_RM_MASK`, and `CLEAR_PRESETBITS_FCSR(fcsr)` normalize printed FCSR values by clearing platform-preset bits 18 and 19.
- `round_mode_t`, `round_mode_name`, `set_rounding_mode()`, and `clear_fcc()` come from `rounding_mode.h`.
- `flt_dir_op_t`, `flt_round_op_t`, operation name arrays, `MAX_ARR`, input arrays such as `fs_f`, `fs_d`, `fs_w`, `fs_l`, and macros such as `UNOPfw`/`UNOPdl` come from included FPU test support.

## Control Flow

`main()` prints a header for directed conversions, then loops `op` from `CEILWS` through `TRUNCLS`, calling `directedRoundingMode()` for each operation. That helper clears FCSR condition flags before each case, executes the selected inline-assembly macro, prints the converted result alongside the source value, and prints the normalized FCSR.

`main()` then prints a header for FCSR-mode conversions and loops `op1` from `CVTDS` through `CVTSL`. `FCSRRoundingMode()` loops over `TO_NEAREST`, `TO_ZERO`, `TO_PLUS_INFINITY`, and `TO_MINUS_INFINITY`; for every input element it clears condition flags, sets the current rounding mode, executes the selected conversion, and prints result/source/FCSR lines.

## Dependencies

- Standard C dependency: `<stdio.h>`.
- Local headers: `rounding_mode.h` and `macro_fpu.h`.
- Requires MIPS hard-float instructions, FCSR access via `cfc1`/`ctc1`, and compiler support for the inline-assembly emitted by the included macros.
- Output stability depends on the input arrays and operation-name arrays supplied by `macro_fpu.h`.

## Integration Points

- Integrates with the MIPS64 none-test suite through `round.vgtest` and `round.stdout.exp`.
- Exercises Valgrind's MIPS FPU conversion helpers, FCSR flag behavior, condition-code clearing, and rounding-mode handling.
- The FCSR normalization is an integration accommodation for hardware differences in NAN2008 and ABS2008 preset bits.

## Risks

- The file assumes enum ordering is contiguous and meaningful for loop bounds.
- The printed string `roundig mode` is misspelled but is part of expected stdout.
- Because included macros write local variables such as `fd_w`, `fd_l`, `fd_f`, `fd_d`, and `fcsr`, changes to those variable names or scopes can break the macro contract.
- Unsupported hard-float builds silently skip coverage, so build configuration must be checked when interpreting a passing result.

## Test/Build Signals

- Active hard-float runs print two long sections: directed conversion operations and FCSR rounding-mode conversion operations.
- Each operation prints converted values and normalized FCSR values; expected-output diffing is the primary correctness signal.
- A build without `__mips_hard_float` returns zero with no substantive stdout from this file.
