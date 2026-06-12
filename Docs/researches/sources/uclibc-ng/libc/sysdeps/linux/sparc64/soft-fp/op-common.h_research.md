# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/op-common.h

## Purpose

`op-common.h` is the shared semantic core of the soft-fp implementation. It defines classification, unpacking, packing, rounding, exception detection, arithmetic, comparison, square root, integer conversion, and format extension/truncation logic independently of limb count.

## Important APIs and Data Structures

Important macros include `_FP_DECL`, `_FP_UNPACK_CANONICAL`, `_FP_UNPACK_SEMIRAW`, `_FP_PACK_CANONICAL`, `_FP_PACK_SEMIRAW`, `_FP_ADD`, `_FP_SUB`, `_FP_NEG`, `_FP_MUL`, `_FP_FMA`, `_FP_DIV`, `_FP_CMP`, `_FP_CMP_EQ`, `_FP_SQRT`, `_FP_TO_INT`, `_FP_TO_INT_ROUND`, `_FP_FROM_INT`, `and _FP_EXTEND_CNAN. The data model is the per-variable triplet X_c`, `X_s`, `X_e plus a limb fraction declared by the selected op-N.h`.

## Control Flow

Macros first classify raw operands into zero, normal, infinity, or NaN. Arithmetic paths special-case NaNs, infinities, zeros, denormals, and signs before executing limb operations. Packing rounds according to `FP_ROUNDMODE`, raises exceptions, and encodes biased exponent and fraction fields.

## Dependencies

It depends on precision headers for format constants, limb headers for `_FP_FRAC_*` operations, and `soft-fp.h` for exception flags, rounding mode, class constants, and policy macros such as `FP_DENORM_ZERO`.

## Integration Points

`quad.h` maps public `FP_*_Q` macros to these common implementations. Every `_Qp_*` arithmetic, comparison, and conversion wrapper routes through this file either directly or via precision-specific aliases.

## Risks

Risks are concentrated in IEEE edge cases: signaling NaNs, signed zeros, denorm flushing, tininess timing, overflow rounding direction, invalid integer conversions, and exception flag ordering.

## Test and Build Signals

Strong signals are exhaustive soft-fp tests for NaNs, infinities, zeros, denormals, rounding modes, exception flags, and cross-format conversions, plus successful builds under both two-limb and four-limb quad configurations.
