# Research: sources/rust/src/tools/clippy/clippy_lints/src/no_mangle_with_rust_abi.rs

## Purpose
Warns when a `#[no_mangle]` function uses the default Rust ABI, which is unstable for cross-language symbol use.

## Important APIs/data structures
`NO_MANGLE_WITH_RUST_ABI` is a late item lint. It inspects HIR `ItemKind::Fn`, parsed `AttributeKind::NoMangle`, and `ExternAbi::Rust`.

## Control flow
`check_item` skips expanded items, collects attributes, extracts the function signature snippet before `fn`, verifies no explicit `extern` is already present, and suggests adding either `extern "C"` or explicit `extern "Rust"` at the calculated insertion span.

## Dependencies
Uses rustc ABI metadata, HIR attributes, source snippets with applicability, byte-position span math, and Clippy diagnostics.

## Integration points
Runs late over function items and relies on HIR function signature spans plus parsed unsafe-attribute forms.

## Risks
Applicability is maybe-incorrect because choosing C ABI is a semantic API decision and explicit Rust ABI may also be intended. Span math depends on the signature snippet containing the expected `fn` token.

## Test/build signals
Tests should include bare `#[no_mangle] fn`, already explicit ABIs, unsafe/no-mangle attribute forms, comments/visibility before `fn`, macro-expanded items, and suggestion placement.
