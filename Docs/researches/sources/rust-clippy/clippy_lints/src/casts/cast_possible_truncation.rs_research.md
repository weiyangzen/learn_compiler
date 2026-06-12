# Research: sources/rust-clippy/clippy_lints/src/casts/cast_possible_truncation.rs

## Purpose

`cast_possible_truncation.rs` implements `CAST_POSSIBLE_TRUNCATION` and enum-specific `CAST_ENUM_TRUNCATION`, detecting casts that may or will drop high bits or precision.

## Important APIs/Data Structures

The entry point is `check(cx, expr, cast_expr, cast_from, cast_to, cast_to_span)`. Helpers include `constant_int`, `get_constant_bits`, `apply_reductions`, and `offer_suggestion`. It uses enum discriminant helpers and integer bit-width utilities.

## Control Flow

`check` classifies integer, enum, and float casts. For integers it computes the effective source bit width, reducing it through operations such as division, remainder, bit-and, shifts, `min`, `clamp`, and `signum`. Pointer-sized integer casts receive target-width suffixes. Enum variant casts can emit definite truncation diagnostics. Non-const non-float cases receive an optional `try_from` or `try_into` suggestion.

## Dependencies

Dependencies include Clippy const evaluation, diagnostics, snippets, `Sugg`, type utilities, expression-origin helpers, const-context checks, rustc ABI integer representation, HIR expressions and resolution, type APIs, and spans.

## Integration Points

The casts dispatcher invokes this before wrap/sign/precision checks for numeric-target casts. It shares `utils` with other cast lints for integer and enum bit widths.

## Risks

Risks include conservative reduction analysis, target-dependent pointer widths, enum repr complexity, and const-context limitations for `try_from`. Suggestions are unspecified because they require error handling.

## Test/Build Signals

Build signals are successful use of rustc ABI and const-eval APIs. Tests should cover integer narrowing, reductions that suppress lint, pointer-sized casts, enum repr and variant discriminants, float truncation, inferred target `_`, const contexts, and `try_from` suggestions.
