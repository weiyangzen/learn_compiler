# Research: sources/rust/compiler/rustc_macros/src/diagnostics/diagnostic.rs

## Purpose

`diagnostic.rs` is the top-level generator for `#[derive(Diagnostic)]`. It turns a parsed struct or enum into an implementation of `rustc_errors::Diagnostic` with an `into_diag` method.

## Important APIs and Data Structures

- `DiagnosticDerive<'a>` owns the `synstructure::Structure` being transformed.
- `DiagnosticDerive::new` constructs the generator.
- `DiagnosticDerive::into_tokens` delegates per-variant processing to `diagnostic_builder::each_variant`.

## Control Flow

For each struct or enum variant, `into_tokens` asks `DiagnosticDeriveVariantBuilder` for preamble code, field-body code, and the mandatory primary message. It emits code that creates `rustc_errors::Diag::new(dcx, level, message)`, initializes suggestion formatting locals, applies type/variant attributes, applies field attributes and arguments, and returns the built diagnostic.

The final generated impl is generic over an emission guarantee `G` and implements `rustc_errors::Diagnostic<'_sess, G>` for the target type.

## Dependencies

It depends on `quote`, `synstructure`, `diagnostic_builder::each_variant`, and `DiagnosticDeriveError` for handled-error fallback token emission.

## Integration Points

The module is called by `diagnostics::diagnostic_derive`, which is exported from `rustc_macros::lib` as the `Diagnostic` derive. Generated code integrates with `rustc_errors::Diag`, `DiagCtxtHandle`, `Level`, and `EmissionGuarantee`.

## Risks

Missing primary messages produce handled compile errors and fallback tokens. Changes to `rustc_errors::Diagnostic` or `Diag::new` signatures require matching updates here. Because `formatting_init` must run before diagnostic body calls, reordering builder output can break suggestion code generation.

## Test and Build Signals

Signals include deriving `Diagnostic` for structs and enums, compile errors for missing `#[diag(...)]`, correct generated `into_diag` behavior for labels/suggestions/subdiagnostics, and rustc UI tests that compare emitted diagnostics.
