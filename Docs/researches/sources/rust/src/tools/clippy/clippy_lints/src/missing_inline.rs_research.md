# Research: sources/rust/src/tools/clippy/clippy_lints/src/missing_inline.rs

## Purpose
Implements `MISSING_INLINE_IN_PUBLIC_ITEMS`, requiring exported callables to carry `#[inline]`.

## Important APIs/Data Structures
`MissingInline` is a late pass. `check_missing_inline_attrs` checks for `Inline` attributes and emits either regular or HIR-keyed diagnostics. `fn_is_externally_exported` avoids functions with external export indicators.

## Control Flow
`check_item` skips external macros, proc-macro crates, and non-exported items. It lints exported free functions unless externally exported, and exported trait default methods. `check_impl_item` skips macro/proc-macro contexts, non-exported impl items, non-functions, and some local non-exported trait cases before checking method attributes.

## Dependencies
Uses HIR item and impl item metadata, effective visibilities, crate types, codegen attributes, associated item containers, and rustc attribute lookup.

## Integration Points
Registered with `declare_lint_pass!(MissingInline => [MISSING_INLINE_IN_PUBLIC_ITEMS])` and runs as a late lint over items and impl items.

## Risks
Exported visibility and trait implementation cases are subtle. Proc-macro crates are skipped wholesale. `#[no_mangle]` or similar external exports would make `#[inline]` ineffective and are excluded.

## Test/Build Signals
Tests should cover public/private functions, default trait methods, inherent methods, trait impl methods, local private traits, proc-macro crate types, `#[inline]` variants, `#[no_mangle]`, and macro-generated items.
