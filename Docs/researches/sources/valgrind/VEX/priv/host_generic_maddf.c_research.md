# Research: sources/valgrind/VEX/priv/host_generic_maddf.c

## Purpose

This file implements generic host-side helpers for fused multiply-add style operations, computing `x * y + z` for 32-bit and 64-bit floating point values. The helpers are explicitly described as backend-only entities: they are not clean IR helpers visible from VEX IR, but are callable from generated backend code when an instruction selector needs an FMA-like fallback.

The implementation is derived from glibc-style software FMA logic. On x86_64 with SSE2 math support it tries to preserve correct ternary-operation rounding by manipulating the floating-point environment and using round-to-odd intermediate results. On platforms without that environment support it falls back to plain `*res = x * y + z`, which is simpler but may not match exact fused semantics in every double-rounding corner case.

## Important APIs/Data Structures

The exported functions are `h_generic_calc_MAddF32(Float* res, Float* argX, Float* argY, Float* argZ)` and `h_generic_calc_MAddF64(Double* res, Double* argX, Double* argY, Double* argZ)`, both declared with `VEX_REGPARM(3)` in the paired header.

The key local data structure is `union vg_ieee754_double`, which overlays a `Double` with IEEE-754 sign, exponent, and mantissa fields. Its bitfield layout is conditional on `VKI_BIG_ENDIAN`, so the helper can inspect and adjust exponent and mantissa bits portably within VEX's endian conventions.

The file defines constants `DBL_MANT_DIG` and `IEEE754_DOUBLE_BIAS` locally rather than depending on libc headers. On the SSE2 path it also defines `ENV_TYPE`, `ROUNDTOZERO`, `RESET_TESTINEXACT`, `TESTINEXACT`, and `FORCE_EVAL`; these macros are central to rounding mode changes and inexact-exception tracking.

## Control Flow

`h_generic_calc_MAddF32` has a short path. Without `ENV_TYPE`, it performs ordinary multiply then add. With SSE2 environment support, it widens inputs to `Double`, computes an exact float-product in double precision, switches to round-toward-zero, adds `z`, forces the addition to happen before exception testing, restores the environment while checking the inexact flag, optionally sets the low mantissa bit for round-to-odd, and finally converts the double result back to `Float`.

`h_generic_calc_MAddF64` is more involved. It first classifies operand exponent ranges and special values. Certain infinities, NaNs, sure overflows, and tiny products bypass to either adjusted additions or plain `x * y + z`. For difficult exponent ranges it rescales `x`, `y`, and/or `z` and records an `adjust` value so the final result can be scaled back.

The core double helper then decomposes multiplication with Dekker's algorithm into `m1 + m2`, decomposes addition with Knuth's algorithm into `a1 + a2`, performs the low-part addition under round-toward-zero, converts that to round-to-odd when needed, and combines/scales the result. The negative-adjust path includes extra subnormal handling to avoid double-rounding mistakes near underflow.

## Dependencies

This file includes `libvex_basictypes.h` for VEX scalar types, `host_generic_maddf.h` for the exported prototypes, and `main_util.h` for utility macros such as `LIKELY`, `UNLIKELY`, and assertions. The x86/SSE2 path depends on inline assembly for `stmxcsr` and `ldmxcsr`; other hosts compile the fallback path because `ENV_TYPE` is not defined.

## Integration Points

The functions are backend helper entry points. Instruction selection or generated host code can call them when native instructions are unavailable or undesirable for the corresponding multiply-add operation. The ABI annotations in the header matter because these are called from generated code, not only from ordinary C.

The helpers integrate with VEX's own type system (`Float`, `Double`) and endian handling (`VKI_BIG_ENDIAN`). They intentionally avoid exposing themselves as frontend IR helpers.

## Risks

The largest risk is semantic drift between fused and non-fused behavior on non-SSE2 builds, where the fallback performs two ordinary operations. The SSE2 path relies on exact details of MXCSR exception and rounding behavior; incorrect compiler scheduling is mitigated by `FORCE_EVAL`, but changes around inline assembly constraints could still be delicate.

The double helper's exponent rescaling and subnormal handling are fragile. Any changes to mantissa sizes, endian bitfields, or spill/ABI assumptions can break rare boundary cases involving infinities, NaNs, overflow, underflow, and inexact rounding.

## Test/Build Signals

Build signals include successful compilation on hosts with and without `__x86_64__ && __SSE2_MATH__`, because those select very different code paths. Tests should compare `MAddF32` and `MAddF64` against a trusted fused operation across normal values, signed zero, infinities, NaNs, overflow boundaries, underflow/subnormal boundaries, and halfway rounding cases. For the SSE2 path, tests should also check that the caller's floating-point rounding mode and exception state are restored as expected.
