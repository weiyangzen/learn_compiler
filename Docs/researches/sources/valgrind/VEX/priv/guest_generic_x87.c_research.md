# Research: sources/valgrind/VEX/priv/guest_generic_x87.c

## Purpose

This file implements shared x86/amd64 helper logic for x87 floating-point conversions, `FXTRACT`, and SSE4.2 `PCMP{E,I}STR{I,M}` string-comparison helpers. It provides C implementations used indirectly by generated guest helper calls so tricky x87/SSE semantics are maintained in one shared place.

## Important APIs/Data Structures

- `convert_f64le_to_f80le(f64, f80)` converts little-endian IEEE754 double bytes to little-endian x87 80-bit extended bytes.
- `convert_f80le_to_f64le(f80, f64)` converts little-endian x87 80-bit extended bytes to little-endian IEEE754 double bytes.
- `x86amd64g_calculate_FXTRACT(arg, getExp)` returns the `FXTRACT` significand or exponent as a double encoded in a `ULong`.
- `compute_PCMPxSTRx(...)` handles validated 8-bit SSE4.2 string-compare immediate forms and returns result vector/index plus OSZACP flags.
- `compute_PCMPxSTRx_wide(...)` handles validated 16-bit string-compare forms.
- Internal helpers include bit-array accessors, `clz32`, `ctz32`, bit-to-byte mask expanders, and output generators for narrow/wide PCMP results.

## Control Flow

The conversion functions decode sign, exponent, and mantissa fields explicitly. They branch for zero/denormal, infinity, signalling NaN, quiet NaN, strange x87 encodings, overflow, underflow, and normal cases, then write the destination bytes. The 80-to-64 path includes limited round-to-nearest behaviour after truncating the mantissa.

`x86amd64g_calculate_FXTRACT` first handles infinities, NaNs, and signed zero to mimic observed hardware behaviour. For finite nonzero inputs it separates sign, significand, and exponent; normalises denormals; constructs a significand double in the 1.x range; constructs the unbiased exponent as a double; and returns one or the other according to `getExp`.

The PCMP helpers reject unvalidated `imm8` values before doing any work. For accepted immediates they derive format, aggregation, polarity, and index/mask mode. They implement equal-each, equal-any, equal-ordered, and range comparisons where supported, compute validity masks from zero/length masks, derive `intRes1`, and pass it to the narrow or wide output generator. The output generator applies polarity, emits either an index result or mask vector, and computes OSZACP flags.

## Dependencies

The file depends on `libvex_basictypes.h` for scalar and vector types, `main_util.h` for assertions/utilities, and `guest_generic_x87.h` for public declarations and shared state-layout definitions. It avoids including x86/amd64-specific defs by copying only the needed OSZACP flag bit shifts locally.

## Integration Points

x86 and amd64 helper code call the conversion and `FXTRACT` helpers from generated code paths. SSE4.2 instruction translations call `compute_PCMPxSTRx` or `compute_PCMPxSTRx_wide` after preparing argument vectors and zero/length masks. The functions update output buffers supplied by the caller and use `Bool` return values to indicate whether a given immediate encoding is implemented.

## Risks

- The conversion routines document known limitations: NaN identity is not preserved, denormal handling is approximate in places, and 80-to-64 rounding is incomplete for some carry cases.
- PCMP support is intentionally limited to validated immediates; callers must handle `False` returns correctly.
- The code assumes little-endian byte layout for conversion APIs.
- Flag-generation constants are copied from x86/amd64 definitions; if those layouts ever changed, this file would need a matching update.
- Several helpers are called from generated code, so assertions or undefined pointer assumptions can become runtime failures inside translated guest execution.

## Test/Build Signals

Floating-point tests should cover zeros, denormals, normals, infinities, signalling/quiet NaNs, overflow/underflow, and `FXTRACT` exponent/significand behaviour against x86/amd64 hardware. SSE4.2 tests should compare all accepted PCMP immediates in ISTR/ESTR and I/M output modes, including validity-mask and flag outcomes. Build signals include successful linkage of x86/amd64 helper call targets.
