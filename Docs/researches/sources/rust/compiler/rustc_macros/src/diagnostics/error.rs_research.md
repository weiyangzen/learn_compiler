# Research: sources/rust/compiler/rustc_macros/src/diagnostics/error.rs

## Purpose

`error.rs` provides common error-reporting helpers for diagnostics proc macros. It converts parsing and validation failures into compiler diagnostics while allowing macro expansion to continue with controlled fallback tokens.

## Important APIs and Data Structures

- `DiagnosticDeriveError` has `SynError` and `ErrorHandled` variants.
- `DiagnosticDeriveError::to_compile_error` emits `syn` compile errors or an unreachable fallback for already-emitted diagnostics.
- `_throw_err` emits a `proc_macro::Diagnostic` after optional decoration and returns `ErrorHandled`.
- `span_err` prefixes errors with `derive(Diagnostic):`.
- `invalid_attr` describes invalid path, name-value, or list attributes.
- Macros `throw_span_err!` and `throw_invalid_attr!` simplify early-returning handled errors.

## Control Flow

Validation code builds `Diagnostic` values with spans, optionally decorates them with notes or helps, emits them immediately, and returns `DiagnosticDeriveError::ErrorHandled`. Callers generally convert that error into fallback token streams so proc-macro expansion does not panic after reporting a user-facing error.

## Dependencies

The file depends on unstable proc-macro diagnostics, `proc_macro2::TokenStream`, `quote`, `syn` spans/errors/meta, and `proc_macro::MultiSpan`.

## Integration Points

All diagnostics derive modules use these helpers for consistent error wording and early-return control flow. The macros are exported within the module tree for builder code.

## Risks

The error prefix mentions `derive(Diagnostic)` even when reused by subdiagnostic logic, which can affect clarity. `ErrorHandled` expands to an unreachable expression, so callers must place it in type-compatible contexts. `invalid_attr` prints paths without generic arguments, which is acceptable for these attributes but incomplete in general.

## Test and Build Signals

Signals include compile-fail UI tests for invalid diagnostic attributes, correctly spanned errors with help text, absence of proc-macro panics after handled errors, and readable fallback behavior when multiple validation errors are emitted.
