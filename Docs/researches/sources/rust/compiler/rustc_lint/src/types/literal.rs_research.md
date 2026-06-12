# Research: sources/rust/compiler/rustc_lint/src/types/literal.rs

## Purpose

This file implements `OVERFLOWING_LITERALS` checking for integer, unsigned integer, char-cast, range endpoint, binary/hex, and floating-point literals. It is used by the `TypeLimits` late lint pass declared in `types.rs`.

## Important APIs and Data Structures

- `lint_literal`: public entry point called from `TypeLimits::check_lit`.
- `int_ty_range` and `uint_ty_range`: exported range helpers also used by comparison limit checks in `types.rs`.
- `lint_int_literal` and `lint_uint_literal`: signed and unsigned literal range checkers.
- `lint_overflowing_range_endpoint`: specialized diagnostic for exclusive ranges whose end is one above the type maximum.
- `report_bin_hex_error`: binary/hex-specific diagnostic with actual truncated/sign-extended values.
- `float_is_infinite`: parser-backed helper for detecting float literals that round to infinity for f16/f32/f64/f128.

## Control Flow

`lint_literal` dispatches based on the type-check result for the literal HIR id. Signed integer literals flow to `lint_int_literal`, which normalizes pointer-sized integer types using target pointer width, accounts for unary negation tracked by `TypeLimits`, and checks the permitted inclusive range without computing `-min`. It prefers binary/hex diagnostics, then range endpoint diagnostics, then general overflowing signed diagnostics.

Unsigned literals flow to `lint_uint_literal`, which skips byte literals, checks target-normalized range, special-cases casts to `char`, then tries range endpoint and binary/hex diagnostics before emitting a general unsigned overflow diagnostic.

Float literals are parsed through `rustc_apfloat` with the target semantic width. If parsing succeeds and the value is infinite, the lint emits an overflowing float literal diagnostic.

## Dependencies

The module depends on HIR parent lookup to identify range and cast contexts, source-map snippets for user-facing literals, `rustc_abi::Integer`/`Size` for truncation and type suggestions, `rustc_apfloat` semantics for float parsing, and `crate::lints` diagnostic structs. It also depends on `TypeLimits`' negated literal state.

## Integration Points

`types.rs` imports `int_ty_range`, `uint_ty_range`, and `lint_literal`. The range endpoint logic integrates with lowered HIR for ranges represented as struct expressions. Char-cast diagnostics integrate with type checking of the parent cast expression. Binary/hex diagnostics use source text to distinguish decimal from `0x`/`0b` forms.

## Risks

The range endpoint special case depends on HIR parent shapes and can miss or misclassify cases if range lowering changes. Negative literal handling depends on `TypeLimits` setting `negated_expr_id` and span before `check_lit`. Binary/hex suffix detection is string-based and assumes standard literal formatting. Pointer-sized ranges are intentionally conservative at 64-bit maxima for cross-target consistency, which can differ from the current target pointer width. Float parsing returns `None` on parse failure, silently suppressing the lint.

## Test/Build Signals

Tests should cover signed/unsigned boundaries, negative minima, `isize`/`usize`, binary and hex literals with and without suffixes, sign-bit suggestions, exclusive range endpoints suggesting inclusive ranges, casts to `char`, surrogate and too-large char values, bytes, and float literals for all supported float widths. Build signals include changes to literal HIR shapes, `rustc_apfloat` APIs, integer layout helpers, and diagnostic payload names.
