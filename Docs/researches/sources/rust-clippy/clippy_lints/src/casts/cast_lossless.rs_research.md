# Research: sources/rust-clippy/clippy_lints/src/casts/cast_lossless.rs

## Purpose

`cast_lossless.rs` implements `CAST_LOSSLESS`, suggesting infallible `From` or `Into` conversions for numeric casts that cannot lose information.

## Important APIs/Data Structures

The entry point is `check(cx, expr, cast_from_expr, cast_from, cast_to, cast_to_hir, msrv)`. Helper `should_lint` classifies integer, float, and bool conversions using bit widths, signedness, `isize`/`usize` exclusions, const-context checks, and `FROM_BOOL` MSRV.

## Control Flow

`check` first verifies the conversion is lossless and not a problematic macro case. It then emits help explaining why `as` can become lossy and suggests `.into()` for inferred target types, `<T>::from(x)` for generic or macro-sensitive type paths, or `T::from(x)` for ordinary target paths.

## Dependencies

Dependencies include Clippy diagnostics, const-context helpers, MSRV constants, source spans, `Sugg`, type-width utilities from casts `utils`, rustc HIR type syntax, type APIs, and hygiene context walking.

## Integration Points

The casts dispatcher calls this for numeric-target casts after truncation and other numeric hazard checks. It uses the HIR target type span to build precise suggestions.

## Risks

Risks include const contexts, macro hygiene, generic type paths, and target-dependent pointer-sized integers. The helper avoids `isize`/`usize` and signed-to-unsigned cases that are not reliably future-proof.

## Test/Build Signals

Build signals are successful compilation with type-width utilities. Tests should cover int widening, signed-to-unsigned exclusions, float widening, bool-to-int MSRV, inferred target type, generic target path, const contexts, and macro-origin casts.
