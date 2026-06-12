# Research: sources/nasm/asm/floats.c

## Purpose
`floats.c` converts NASM floating-point constants into byte encodings for supported IEEE-like formats and packed BCD. It also manages assembler float options for denormal handling and rounding mode.

## Important APIs/Data Structures
- `float_const(const char *str, int s, uint8_t *result, enum floatize ffmt)` converts one token string and sign to encoded bytes.
- `float_deffmt(int bytes)` returns the default float format enum for a byte width.
- `float_option(const char *option)` sets rounding and denormal-as-zero options.
- `const struct ieee_format fp_formats[FLOAT_ERR]` describes byte count, mantissa bits, explicit integer bit, exponent bits, and floatize offset for each supported format.
- Internal `fp_limb`/`fp_2limb` arrays hold high-precision mantissas.
- `enum floats` classifies generated values as zero, denormal, normal, infinity, quiet NaN, or signaling NaN.

## Control Flow
Decimal conversion begins in `ieee_flconvert()`, which parses significand and exponent, normalizes decimal digits into a binary mantissa, and multiplies by powers of five using `float_multiply()`. Binary/octal/hex-style float constants use `ieee_flconvert_bin()`, which parses digits directly in base `2^bits` and reads `p` exponents. Both return a high-precision mantissa and binary exponent.

`float_const()` selects special constants, packed BCD, decimal, or radix-prefixed conversion, then classifies the value against the target exponent range. Normal and denormal paths shift mantissas into target layout, round via `ieee_round()`, detect underflow/overflow, set exponent/significand bits, and finally emit bytes in target order. Infinity and NaN paths synthesize exponent-all-ones encodings and set quiet/signaling bits. `float_option()` updates static `daz` and `rc`.

## Dependencies
The module includes `nasm.h`, `floats.h`, and `error.h`. It uses NASM character helpers such as `nasm_hexval()`, warning classes for float overflow/underflow/denormal/truncation, endian-independent byte emission logic, and format enum values from core NASM definitions.

## Integration Points
Data pseudo-op parsing and expression floatize operators call `float_const()`. Directive handling calls `float_option()` for `[FLOAT ...]`. `float_deffmt()` is used by data-definition code to choose a float format from element size. Warnings emitted here flow through `error.c` and can reach listing output.

## Risks
Floating conversion is precision- and rounding-sensitive. The high-precision limb math, exponent caps, denormal shifts, and round-to-nearest-even logic are all correctness-critical. Option state is file-static and global, so `[FLOAT]` directives affect later constants. Packed BCD only supports 80-bit formats. The `fp_formats` table must remain aligned with `enum floatize`; table drift will corrupt output. A duplicated-looking `FLOAT_128H` table line is visible in the source and should be treated as a build-sensitive area.

## Test/Build Signals
Tests should encode zero, negative zero, normal values, boundary normals, denormals with and without `daz`, overflow to infinity, quiet/signaling NaNs, explicit infinity tokens, decimal exponents with underscores, binary/octal/hex constants with `p` exponents, packed BCD, all supported byte widths, floatize offsets for 80/128-bit split forms, and all rounding modes (`near`, `zero`, `down`, `up`, `default`). Build checks should catch format-table syntax or enum alignment errors.
