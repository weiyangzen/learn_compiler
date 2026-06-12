# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/diagnostic/on_unknown.rs

## Purpose
Parses `#[diagnostic::on_unknown(...)]`, used to customize diagnostics for failed/unknown imports.

## Important APIs/data structures
`OnUnknownParser` is a stateful `AttributeParser` with span plus optional `Directive`. It produces `AttributeKind::OnUnknown`.

## Control flow
The parser checks the `diagnostic_on_unknown` feature, records the attribute span, validates allowed target placement, parses directive list items with `Mode::DiagnosticOnUnknown`, and merges duplicate directives. Finalization returns `OnUnknown` if the attribute was present.

## Dependencies
Uses `diagnostic` shared parsing, `MISPLACED_DIAGNOSTIC_ATTRIBUTES`, `DiagnosticOnUnknownOnlyForImports`, and parser/context prelude types.

## Integration points
The directive is attached to import-related HIR attributes so later name-resolution diagnostics can render custom messages.

## Risks
`Mode::DiagnosticOnUnknown` only permits `{This}` as a special placeholder; any changes in downstream naming must be reflected in this mode.

## Test/build signals
Cover feature gating, valid import placement, misplaced targets, duplicate options, disallowed placeholders, and malformed/non-list input.
