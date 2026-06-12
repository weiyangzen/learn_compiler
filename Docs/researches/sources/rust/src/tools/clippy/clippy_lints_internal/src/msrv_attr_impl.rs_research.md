# Research: sources/rust/src/tools/clippy/clippy_lints_internal/src/msrv_attr_impl.rs

## Purpose
This internal lint checks that an `EarlyLintPass` implementation for a lint struct containing an `MsrvStack` field also includes the `extract_msrv_attr!()` macro via a generated `check_attributes` method.

## Important APIs/Data Structures
The pass is `MsrvAttrImpl`, declared for `MISSING_MSRV_ATTR_IMPL`. It inspects trait impls, trait self types, struct fields, and item names, then emits a machine-applicable suggestion.

## Control Flow
`check_item` matches trait implementations, resolves the implemented trait, and verifies it is `rustc_lint::passes::EarlyLintPass`. It then checks whether the self type is a struct whose fields' type arguments include `clippy_utils::msrvs::MsrvStack`. If no impl item is named `check_attributes`, it suggests inserting `extract_msrv_attr!();` just after the impl opening brace.

## Dependencies
The lint depends on `internal_paths::EARLY_LINT_PASS` and `internal_paths::MSRV_STACK`, rustc type walking via `GenericArgKind`, and `clippy_utils::source::snippet`.

## Integration Points
Registered in `lib.rs` as a late pass. It protects the Clippy convention that MSRV-aware early lints must parse `#[clippy::msrv]` attributes consistently.

## Risks
The check is tailored to `EarlyLintPass`; late-pass MSRV handling is outside this file. Suggestion correctness depends on `span_through_char(item.span, '{')` finding the desired insertion span.

## Test/Build Signals
UI tests should compile examples with and without `extract_msrv_attr!()` and verify the suggested insertion remains machine-applicable after rustfmt.
