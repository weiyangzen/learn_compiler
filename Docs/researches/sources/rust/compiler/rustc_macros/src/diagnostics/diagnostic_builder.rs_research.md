# Research: sources/rust/compiler/rustc_macros/src/diagnostics/diagnostic_builder.rs

## Purpose

`diagnostic_builder.rs` contains the per-variant builder used by `#[derive(Diagnostic)]`. It parses diagnostic attributes, validates field types, tracks message/code state, and emits calls that populate `rustc_errors::Diag`.

## Important APIs and Data Structures

- `each_variant` validates struct/enum inputs, configures move bindings, and emits a `match self` over variants.
- `DiagnosticDeriveVariantBuilder` stores `formatting_init`, variant span, `field_map`, primary `message`, and duplicate-detection state for `code`.
- Key methods: `primary_message`, `preamble`, `body`, `generate_structure_code_for_attr`, `generate_field_code`, `generate_field_attrs_code`, `generate_inner_field_code`, `add_spanned_subdiagnostic`, `add_subdiagnostic`, and `span_and_applicability_of_ty`.

## Control Flow

Type or variant attributes are processed first. `#[diag("...", code = ...)]` sets the required primary message and optional error code. Other structure-level attributes may add notes, helps, warnings, or note-once/help-once calls, while field-only attributes such as labels and suggestions are rejected at that level.

Field processing emits plain `diag.arg(name, value)` calls for fields that have only doc comments. For attributed fields, it handles `#[skip_arg]`, `#[primary_span]`, `#[subdiagnostic]`, labels, notes, helps, warnings, and suggestions. `FieldInnerTy` allows optional, vector, and boolean wrapper behavior where appropriate. Suggestions accept either a `Span` or a `(Span, Applicability)` tuple, merge any static applicability from the attribute, and emit styled `span_suggestions_with_style` calls after generating formatted code variables.

## Dependencies

The builder depends on `syn`, `synstructure`, `quote`, shared diagnostic errors, `Message`, and utilities for field maps, type matching, `SetOnce`, subdiagnostic parsing, suggestion formatting, and doc-comment filtering.

## Integration Points

It is used exclusively by `diagnostic.rs` to generate `rustc_errors::Diagnostic` implementations. It shares `SubdiagnosticVariant` and `SubdiagnosticKind` parsing with subdiagnostic derives so field and structure attributes use common syntax.

## Risks

Tuple structs are rejected during field generation. `#[primary_span]` ordering matters because it overwrites diagnostic span before labels. Type validation relies on syntactic path matching, so aliases may not be accepted. Suggestion handling for `Vec` fields is intentionally limited to avoid ambiguity. Duplicate code/applicability fields are detected through `SetOnce`; missing checks can create confusing generated code.

## Test and Build Signals

Signals include compile-pass tests for each supported attribute, compile-fail tests for invalid placement/type/duplicates, UI tests for generated labels and suggestions, and regression tests around `Option`, `Vec`, `bool`, `(Span, Applicability)`, and field-reference formatting in suggestion code.
