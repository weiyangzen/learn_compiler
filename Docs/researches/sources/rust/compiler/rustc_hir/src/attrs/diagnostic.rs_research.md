# Research: sources/rust/compiler/rustc_hir/src/attrs/diagnostic.rs

## Purpose

This file models parsed diagnostic attribute payloads, especially the `#[diagnostic::...]` family and `#[rustc_on_unimplemented]`. It stores user-authored diagnostic templates, nested filters, and runtime arguments needed to produce custom error messages, labels, notes, and parent labels.

## Important APIs/Data Structures

`Directive` is the main parsed attribute representation. It contains nested `(Filter, Directive)` entries plus optional message, label, notes, and parent-label templates. `CustomDiagnostic` is the evaluated output. `FormatString`, `Piece`, and `FormatArg` represent diagnostic message templates. `Filter`, `Predicate`, `Flag`, `NameValue`, `Name`, `FilterFormatString`, and `LitOrArg` represent `on(...)` filters. `FilterOptions` carries runtime facts such as self types, desugaring kind, obligation cause, crate locality, directness, and generic substitutions.

## Control Flow

`Directive::visit_params` walks nested filters and format strings so later validation can check that referenced generics belong to the annotated item. `Directive::eval` evaluates matching nested directives first when filter options exist, then overlays the current directive. `CustomDiagnostic::update` fills message, label, and parent label only if unset, while always appending notes. `Predicate::eval` recursively applies boolean logic over flags and name-value matches; `FilterOptions` provides the concrete matching behavior.

## Dependencies

The file depends on AST attribute data structures, span/symbol types, `DesugaringKind`, `thin_vec`, `tracing::debug`, and the local `PrintAttribute` trait. It imports keyword symbols such as `Self` through `rustc_span::kw`.

## Integration Points

`AttributeKind` stores diagnostic directives in variants such as `OnConst`, `OnMove`, `OnUnimplemented`, `OnUnknown`, and `OnUnmatchArgs`. Trait obligation diagnostics can pass `FormatArgs` and `FilterOptions` to evaluate messages based on actual type parameters, desugaring context, and obligation cause.

## Risks

Fallback behavior preserves unknown generic placeholders rather than failing during formatting, so validation must run separately through `visit_params`. `Directive::eval` asserts that rustc-on-unimplemented directives should not be evaluated without filter options. Overlay ordering matters: nested matching directives can be overridden only for fields left unset, while notes accumulate. Filter name matching depends on string rendering of generic arguments and desugaring names, so formatting drift can silently change diagnostics.

## Test/Build Signals

Relevant signals are UI tests for `#[rustc_on_unimplemented]`, diagnostic namespace attributes, generic placeholder validation, desugaring-specific messages such as `?`, and snapshot tests that assert emitted labels/notes. A normal `rustc_hir` build checks derives and serialization for the parsed structures.
