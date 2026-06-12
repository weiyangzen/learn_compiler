# Research: sources/rust/library/compiler-builtins/libm/src/math/support/float_traits.rs

## Purpose
This module defines shared float abstractions used by generic `libm` algorithms. It gives `f16`, `f32`, `f64`, and optional `f128` a common API for bit layout, constants, NaN classification, widening/narrowing, and basic operations.

## Important APIs/Data Structures
`Float` is the central trait, with associated integer types, IEEE layout constants, bit masks, constructors, `to_bits`, `from_bits`, `from_parts`, `eq_repr`, `normalize`, `copysign`, and `fma`. `HalfRep<F>` and `IntTy<F>` expose associated helper types. `DFloat` and `HFloat` model double-width and half-width float relationships. `f32_from_bits`, `f32_to_bits`, `f64_from_bits`, and `f64_to_bits` are const transmute shims.

## Control Flow
The `float_impl!` macro implements `Float` for each enabled primitive. Methods choose intrinsics when `intrinsics_enabled` is set and otherwise call generic math fallbacks. NaN constants and qNaN/sNaN classification account for MIPS polarity.

## Dependencies
It depends on integer traits, `DisplayHex`, `cfg_if!`, generic `fabs`/`copysign`, and FMA functions from the parent math module. It uses `core::{fmt, mem, ops}`.

## Integration Points
Generic math kernels use this trait to avoid duplicating bit manipulation across float widths. Hex parsing, status tests, and assertion macros rely on the constants and bit equality helpers.

## Risks
NaN representation differs on MIPS and some x87 paths may quiet signaling NaNs. Const transmute helpers are safe for POD bit casts but are MSRV workarounds that should be kept narrow. `exp_unbiased` is documented as not handling zero/subnormals as a full `ldexp` helper.

## Test/Build Signals
Unit tests check constants, NaN bit patterns, exponent extraction, and `from_parts` for each enabled float width.
