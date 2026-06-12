# Research: sources/rust-clippy/clippy_lints/src/inherent_to_string.rs

## Purpose
`inherent_to_string.rs` implements `INHERENT_TO_STRING` and `INHERENT_TO_STRING_SHADOW_DISPLAY`. It detects inherent `to_string(&self) -> String` methods and prefers `Display`, with a stronger correctness lint when the inherent method shadows an existing `Display` implementation.

## Important APIs/data structures
The stateless `InherentToString` pass checks `ImplItemKind::Fn` signatures. `show_lint` obtains the receiver type, checks whether it implements the diagnostic `Display` trait, and selects the appropriate lint.

## Control flow
`check_impl_item` filters to safe Rust ABI functions named `to_string`, with exactly implicit self, no non-lifetime generics, non-expanded span, `String` return type, and no trait requirement. Matching items are sent to `show_lint`, which peels references from self and emits either the shadowing lint or the style lint with help text.

## Dependencies
The lint depends on return type helpers, trait-reference detection, rustc ABI and HIR function signatures, `implements_trait`, and diagnostic item lookup for `Display` and `String`.

## Integration points
`lib.rs` registers `InherentToString` as a late pass. It complements the separate `to_string_trait_impl` lint by targeting inherent methods, not direct `ToString` trait impls.

## Risks
It intentionally ignores trait-provided `to_string` requirements and functions with extra type or const generics. The shadowing lint depends on trait implementation detection and could be affected by complex generic bounds.

## Test/build signals
Tests should cover inherent methods with and without `Display`, trait impl methods, generic/lifetime-only signatures, unsafe/extern methods, wrong return types, and macro expansion. Build signals include HIR signature and language item API changes.
