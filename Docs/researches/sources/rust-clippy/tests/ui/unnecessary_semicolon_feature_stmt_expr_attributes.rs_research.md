# Research: sources/rust-clippy/tests/ui/unnecessary_semicolon_feature_stmt_expr_attributes.rs

## Purpose

This focused fixture checks `clippy::unnecessary_semicolon` with the `stmt_expr_attributes` feature enabled so attributed statement expressions are handled correctly.

## Important APIs/Data Structures

Primary lint surface: `clippy::unnecessary_semicolon`. Functions: `main`.

## Control Flow

`main` drives the primary positive and negative examples; match expressions cover branch-sensitive diagnostics. Expected diagnostics are encoded with 1 `//~` annotations.

## Dependencies

UI directives/features: `[feature(stmt_expr_attributes)`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_semicolon_feature_stmt_expr_attributes.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

main risk is diagnostic span drift when Clippy or rustc changes HIR lowering, type inference, or formatting of suggestions.

## Test/Build Signals

Important signals: 1 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_semicolon` (1). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
