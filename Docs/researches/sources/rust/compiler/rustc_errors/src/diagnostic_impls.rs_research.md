# Research: sources/rust/compiler/rustc_errors/src/diagnostic_impls.rs

## Purpose
This file contains small reusable diagnostic argument and subdiagnostic implementations. It provides common building blocks used by higher-level diagnostics without requiring every caller to hand-write formatting or span-label logic.

## Important APIs and data structures
`DiagLocation` implements `IntoDiagArg` by converting a caller location to a string. `DiagSymbolList<S>` wraps a vector of symbols or displayable values and formats them as a backtick-quoted list separated by "and". `SingleLabelManySpans` applies one label to many spans. The derived subdiagnostics `ExpectedLifetimeParameter`, `IndicateAnonymousLifetime`, and `ElidedLifetimeInPathSubdiag` model the common elided-lifetime-in-path diagnostic pieces.

## Control flow
`DiagSymbolList` can be built from a `Vec` or iterator and later consumed into a `DiagArgValue::StrListSepByAnd`. `SingleLabelManySpans::add_to_diag` calls `diag.span_labels`. The lifetime subdiagnostics are expanded by `rustc_macros::Subdiagnostic` into code that adds labels or verbose suggestions using their annotated fields.

## Dependencies
The file depends on `rustc_error_messages` for diagnostic argument conversion, `rustc_macros::Subdiagnostic` for generated subdiagnostic implementations, and `rustc_span` for `Span` and `Symbol`. It uses `Diag`, `EmissionGuarantee`, and `Subdiagnostic` from this crate.

## Integration points
`lib.rs` re-exports these types. `elided_lifetime_in_path_suggestion` in `lib.rs` constructs `ElidedLifetimeInPathSubdiag` from source-map accessibility and path spans. Diagnostic derive users can include these subdiagnostics as nested components.

## Risks
The display-oriented `DiagSymbolList` assumes backtick quoting is always appropriate. `SingleLabelManySpans` uses a static label, so callers needing localized or argument-formatted labels must use a different path. The derive attributes are part of the diagnostic macro contract; changes to macro syntax or fluent keys can break generated behavior.

## Test/build signals
No local tests exist. Build-time expansion of `#[derive(Subdiagnostic)]` is the main immediate signal. End-to-end coverage comes from diagnostics that use elided lifetime suggestions and symbol-list arguments in compiler UI tests.
