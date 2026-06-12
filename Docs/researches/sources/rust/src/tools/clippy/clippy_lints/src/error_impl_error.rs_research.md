# Research: sources/rust/src/tools/clippy/clippy_lints/src/error_impl_error.rs

## Purpose
Defines `ERROR_IMPL_ERROR`, a restriction lint discouraging exported public types or type aliases named `Error` that implement `std::error::Error`.

## Important APIs/Data Structures
`ErrorImplError` is a `LateLintPass`. It checks `ItemKind::TyAlias` and `ItemKind::Impl`. `is_visible_outside_module` filters out private or module-restricted definitions using rustc visibility.

## Control Flow
For type aliases named `Error`, the pass resolves the alias type and checks whether it implements the diagnostic `Error` trait. For impl items, it finds impls of the diagnostic `Error` trait, resolves the self type's local item ident, verifies it is named `Error`, and lints with a note on the impl location.

## Dependencies
Uses `clippy_utils::ty::implements_trait`, diagnostic symbols, HIR item inspection, `MaybeResPath`, rustc visibility, and diagnostic helpers.

## Integration Points
Runs after type information is available and integrates with rustc diagnostic item lookup for `Error`.

## Risks
The lint is policy-oriented and may conflict with crate conventions. Reexports are considered through effective visibility, while private module-local errors are intentionally skipped.

## Test/Build Signals
Tests should include public and private `Error` structs/enums, aliases to error types, non-error aliases, trait impl notes, and restricted visibilities such as `pub(self)`.
