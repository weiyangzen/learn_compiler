# Research: sources/rust-clippy/clippy_lints/src/casts/cast_precision_loss.rs

## Purpose

`cast_precision_loss.rs` implements `CAST_PRECISION_LOSS`, warning when integer-to-float casts may lose integer precision.

## Important APIs/Data Structures

The entry point is `check(cx, expr, cast_from, cast_to)`. It uses integer bit-width utilities, `is_isize_or_usize`, and float mantissa widths for `f32` and `f64`.

## Control Flow

`check` requires an integral source type and a float target. It lints when the source is pointer-sized or has at least as many bits as the float type's storage width, then reports the source width and target mantissa width. Smaller fixed-width integer casts to floats are ignored.

## Dependencies

Dependencies include Clippy diagnostics and type helpers, rustc HIR expressions, rustc type APIs for integer and float types, and the parent lint constant.

## Integration Points

The casts dispatcher calls this for numeric-to-numeric casts. It is a warning-only analysis and does not offer a code rewrite.

## Risks

Risks include simplified precision modeling and missing `f16`/`f128` support. Pointer-sized integers are conservatively treated as up to 64 bits depending on target architecture.

## Test/Build Signals

Build signals are successful use of float bit-width APIs. Tests should cover integer-to-f32/f64 widths around mantissa limits, `usize`/`isize`, fixed small integers, float-to-float casts handled elsewhere, and unsupported float widths.
