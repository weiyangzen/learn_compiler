# Research: sources/rust/compiler/rustc_lint/src/invalid_from_utf8.rs

## Purpose

`invalid_from_utf8.rs` implements lints for calls to UTF-8 conversion APIs with byte literals or byte arrays that are statically known to be invalid UTF-8. Checked APIs warn because they always return an error; unchecked APIs deny because constructing a `str` from invalid UTF-8 is undefined behavior.

## Important APIs and Data Structures

- `INVALID_FROM_UTF8_UNCHECKED`: deny-by-default lint for `std::str::from_utf8_unchecked`, `from_utf8_unchecked_mut`, and inherent `str::` forms.
- `INVALID_FROM_UTF8`: warn-by-default lint for checked `from_utf8` and `from_utf8_mut` forms.
- `InvalidFromUtf8`: late lint pass.
- `check_expr`: resolves one-argument calls, extracts literal bytes, validates with `std::str::from_utf8`, and emits `InvalidFromUtf8Diag`.

## Control Flow

The pass matches call expressions with exactly one argument. The callee must be a path resolving to a diagnostic item in the set of checked, unchecked, mutable, and inherent UTF-8 conversion APIs. A local closure builds the method display name, extracts `valid_up_to` from `Utf8Error`, selects the checked or unchecked lint, and emits the correct diagnostic variant.

Before examining the argument, the pass follows initializer information through `cx.expr_or_init_with_outside_body` and strips address-of wrappers. It then handles byte string literals directly, or array literals whose elements are all byte or integer literals that can be converted to `u8`. If `std::str::from_utf8` rejects the collected bytes, the lint fires on the source span for the literal or array.

## Dependencies

The file depends on HIR expressions, AST literal kinds, diagnostic item symbols from `rustc_span::sym`, `Utf8Error`, late lint context APIs, and the `InvalidFromUtf8Diag` diagnostic enum from `crate::lints`.

## Integration Points

`InvalidFromUtf8` is registered as a builtin module late lint pass in `lib.rs`. It relies on diagnostic item naming rather than textual path matching, so it covers reexports or inherent forms that resolve to the same known APIs.

## Risks

The lint intentionally only handles literals and fully literal arrays. It will not fold arbitrary constants, repeat arrays, computed byte values, or nonlocal expressions unless `expr_or_init_with_outside_body` exposes a literal initializer. Integer literal elements are cast to `u8`, so tests should confirm truncation behavior matches compiler expectations. Diagnostic item coverage must stay synchronized with the APIs rustc marks for `str_from_utf8` variants.

## Test/Build Signals

Build signals include successful lint registration and diagnostic emission. Behavioral tests should cover checked versus unchecked APIs, mutable variants, inherent `str::` variants, byte strings, `&`-wrapped literals, byte arrays with byte and integer literals, valid UTF-8 suppression, nonliteral suppression, and diagnostics reporting the correct `valid_up_to` offset.
