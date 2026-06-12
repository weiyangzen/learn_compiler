# Research: sources/rust-clippy/clippy_lints/src/casts/cast_possible_wrap.rs

## Purpose

`cast_possible_wrap.rs` implements `CAST_POSSIBLE_WRAP`, warning on unsigned-to-signed integer casts that may wrap when the source value is too large.

## Important APIs/Data Structures

The entry point is `check(cx, expr, cast_op, cast_from, cast_to, msrv)`. Important data are `ALLOWED_POINTER_SIZES` and internal `EmitState`, which records whether a lint is unconditional or depends on a pointer width.

## Control Flow

`check` obtains integer bit widths, rejects signed sources and unsigned targets, and evaluates whether source and target have equal widths or may have equal widths through `usize`/`isize` on supported pointer sizes. It emits a message with pointer-size context when needed and, on `INTEGER_SIGN_CAST` MSRV, suggests `.cast_signed()` or `.cast_unsigned()` for intentional sign casts.

## Dependencies

Dependencies include Clippy diagnostics, MSRV helpers, `Sugg`, rustc HIR expressions, type APIs, and casts `utils`.

## Integration Points

This module is called from `Casts::check_expr` for numeric-to-numeric casts after possible truncation checks.

## Risks

Risks include target-dependent architecture assumptions and future pointer widths. The allowed pointer-size list must track Rust's supported `usize`/`isize` widths.

## Test/Build Signals

Build signals are successful integration with casts `utils::is_signedness_cast`. Tests should cover same-width unsigned-to-signed casts, pointer-sized combinations, non-wrapping width changes, signed sources, unsigned targets, 16-bit pointer notes, and MSRV-gated method suggestions.
