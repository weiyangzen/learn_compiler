# Research: sources/rust/compiler/rustc_macros/src/diagnostics/utils.rs

## Purpose

`utils.rs` provides shared parsing, validation, type-shape, field-mapping, suggestion-formatting, and subdiagnostic-kind utilities for the `Diagnostic` and `Subdiagnostic` derives.

## Important APIs and Data Structures

- Unique code names: thread-local `CODE_IDENT_COUNT` and `new_code_ident`.
- Type helpers: `type_matches_path`, `type_is_unit`, `type_is_bool`, `report_type_error`, `report_error_if_not_applied_to_applicability`, and `report_error_if_not_applied_to_span`.
- `FieldInnerTy` abstracts plain, `Option<T>`, and `Vec<T>` fields and can wrap generated code in conditionals or loops.
- `FieldInfo`, `SetOnce`, `SpannedOption`, and `FieldMap` support builder state and duplicate detection.
- Formatting helpers: `build_format`, `build_field_mapping`, `parse_suggestion_values`, and `build_suggestion_code`.
- Enums: `Applicability`, `AllowMultipleAlternatives`, `SuggestionKind`, and `SubdiagnosticKind`.
- `SubdiagnosticVariant::from_attr` parses diagnostic attribute syntax into a kind and optional `Message`.
- `should_generate_arg` and `is_doc_comment` classify fields/attributes.

## Control Flow

Builders use field maps to resolve `{field}` references in suggestion code and generate `format!` arguments only for referenced fields. `FieldInnerTy::with` decides whether generated code runs directly, inside `if let Some`, inside a `for` loop, or behind a boolean guard.

`SubdiagnosticVariant::from_attr` recognizes labels, notes, helps, warnings, suggestions, and multipart suggestions. It parses optional first-position messages, nested `code`, `applicability`, and `style` arguments, validates allowed combinations, initializes generated code variables, and recovers from deprecated suffix styles with help diagnostics.

## Dependencies

The module depends on `std` collections, `RefCell`, `FromStr`, `syn`, `synstructure`, `quote`, shared diagnostic error helpers, and `Message`.

## Integration Points

Both `diagnostic_builder.rs` and `subdiagnostic.rs` rely on this module for common syntax and semantics. The parsed applicability and suggestion styles generate tokens for `rustc_errors::Applicability` and `rustc_errors::SuggestionStyle`.

## Risks

Type recognition is path-suffix based and can mis-handle aliases or unusual imports. `single_generic_type` panics if used on malformed `Option`/`Vec` paths, relying on prior syntactic checks. `build_format` implements custom brace scanning and must match Rust formatting expectations well enough for diagnostic suggestion code. The thread-local identifier counter makes generated names deterministic per macro-expansion thread but still requires avoiding cross-expansion assumptions.

## Test and Build Signals

Signals include tests for field-reference formatting, escaped braces, multiple suggestion alternatives, invalid applicability/style strings, duplicate fields, `Option`/`Vec`/`bool` behavior, deprecated suggestion suffix warnings, and invalid attribute recovery.
