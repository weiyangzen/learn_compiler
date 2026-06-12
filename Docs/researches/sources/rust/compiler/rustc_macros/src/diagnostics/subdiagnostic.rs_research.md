# Research: sources/rust/compiler/rustc_macros/src/diagnostics/subdiagnostic.rs

## Purpose

`subdiagnostic.rs` implements `#[derive(Subdiagnostic)]`, generating `rustc_errors::Subdiagnostic::add_to_diag` implementations for reusable labels, notes, helps, warnings, normal suggestions, and multipart suggestions.

## Important APIs and Data Structures

- `SubdiagnosticDerive` owns the generated diagnostic variable identifier and emits the final impl.
- `SubdiagnosticDeriveVariantBuilder` tracks per-variant fields, primary span, applicability, suggestion parts, nested subdiagnostics, formatting initialization, enum status, and parent context.
- `KindsStatistics` summarizes which subdiagnostic kinds are present and whether applicability is static.
- Key methods include `identify_kind`, `generate_field_arg`, `generate_field_attr_code`, `generate_field_code_inner`, field-path/list handlers, and finalization logic for emitting the actual diagnostic calls.

## Control Flow

The derive validates that the input is a struct or enum and rejects unsupported type attributes on enums except doc comments. It binds fields by move, then builds a `match self` arm for each variant. Variant attributes identify one or more subdiagnostic kinds and messages through `SubdiagnosticVariant::from_attr`.

Fields without attributes are inserted into a `DiagArgMap`-like `sub_args` collection for message interpolation. Field attributes set the primary span, applicability, suggestion parts, or nested subdiagnostic calls. Normal suggestions require a single primary span; multipart suggestions require one or more `#[suggestion_part(code = "...")]` spans. Applicability can come from static attributes or an `Applicability` field.

## Dependencies

The module depends on `syn`, `synstructure`, `quote`, shared diagnostics errors, `Message`, and utility helpers for field maps, type checks, suggestion-code formatting, unique code identifiers, doc-comment filtering, and subdiagnostic parsing.

## Integration Points

`diagnostics::subdiagnostic_derive` calls this generator from the crate root `Subdiagnostic` derive. Generated code integrates with `rustc_errors::Subdiagnostic`, `Diag`, `EmissionGuarantee`, suggestion styles, applicability, and `IntoDiagArg`.

## Risks

Normal and multipart suggestion rules are mutually constrained; incorrect attribute combinations produce errors or fallback code. Type matching is syntactic, so type aliases for `Span` or `Applicability` may not be accepted. Missing suggestion parts, missing primary spans, or redundant applicability fields can make generated diagnostics invalid. The generated code depends on stable `rustc_errors` method names.

## Test and Build Signals

Signals include compile-pass and compile-fail tests for every subdiagnostic kind, enum variants, nested subdiagnostics, static and field applicability, single and multipart suggestions, optional/vector wrappers, and generated messages with interpolated arguments.
