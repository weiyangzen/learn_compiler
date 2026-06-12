# Research: sources/valgrind/none/tests/arm/vcvt_fixed_float_VFP.c

## Purpose

`vcvt_fixed_float_VFP.c` is a standalone VFP conversion test for fixed-point immediate variants of `vcvt` between 32-bit integers and single/double precision floating point. It exercises signed and unsigned directions, both `#1` and `#32` fractional-bit immediates, and prints numeric or raw integer results for boundary and representative input values.

## Important APIs and Data Structures

- `ULong` and `UInt` provide explicit raw result widths for conversion outputs.
- `s32_to_f32_imm1/imm32()` and `u32_to_f32_imm1/imm32()` use inline assembly constraints with `=w`/`0` to convert core integer inputs to F32 results.
- `s32_to_f64_*()` and `u32_to_f64_*()` use a local `double block[]`, `vmov` to place the integer bits into an S register alias, `vcvt.f64.*`, and `vstr` to capture the result.
- `f64_to_s32_*()`, `f64_to_u32_*()`, `f32_to_s32_*()`, and `f32_to_u32_*()` convert floating inputs back to fixed-point integer forms and return raw stored bits.
- `try_*()` wrappers call each `#32` variant followed by the `#1` variant and format the result line.

## Control Flow

`main()` runs eight conversion groups. The integer-to-float groups test `0`, `1`, all integers from `100` through `199`, and edge bit patterns around signed/unsigned 32-bit extremes. The float-to-integer groups test `0.0`, `1.0`, `-1.0`, `NaN`, and a range from about `-100000.01` to `90000` in `10000` increments. Blank lines separate the groups.

Each noinline conversion function performs one specific `vcvt` instruction form. The helper wrappers make the output stable by always printing both immediate sizes for the same input before moving to the next input value.

## Dependencies

The file uses `<stdio.h>` for output and `<string.h>` for `memset`. It requires GCC-style ARM inline assembly, VFP registers, and assembler support for fixed-point immediate `vcvt` forms. It assumes the target's floating-point exception and NaN behavior match the expected-output baseline.

## Integration Points

This program integrates as a Valgrind ARM expected-output test. It specifically probes VFP decode and execution for the immediate fractional-bit field on `vcvt`, which is easy to mishandle because the same mnemonic family covers signed, unsigned, F32, F64, and opposite conversion directions. The raw hexadecimal output for integer results makes bit-level comparison possible.

## Risks

Some functions use typed arrays and pointer casts to read raw output slots, so endianness and ABI assumptions matter. Floating-point NaN conversion and out-of-range behavior can differ across hardware or translator implementations. The inline assembly manually aliases S and D registers, and incorrect clobbers would compromise results. The output is lengthy because of loops over many values, so changing loop bounds or print precision would require expected-output updates.

## Test/Build Signals

A valid build must accept all `vcvt.*.* #imm` forms. A passing run exits with status `0` and emits deterministic conversion lines. In the Valgrind harness, the significant signal is exact stdout comparison, including scientific notation formatting for F32/F64 results and raw `0x` words for integer destination results.
