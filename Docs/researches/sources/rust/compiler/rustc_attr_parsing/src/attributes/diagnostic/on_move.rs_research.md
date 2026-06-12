# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/diagnostic/on_move.rs

## Purpose
Parses `#[diagnostic::on_move(...)]`, which customizes diagnostics involving moved ADT values.

## Important APIs/data structures
`OnMoveParser` stores the first span and an optional `Directive`. It exposes shared `parse` logic and emits `AttributeKind::OnMove`.

## Control flow
Parsing exits unless the `diagnostic_on_move` feature is enabled. It records the span, requires an ADT target, parses a diagnostic directive with `Mode::DiagnosticOnMove`, and merges duplicate directives. Finalization returns an attribute only if an attribute span was observed.

## Dependencies
Uses shared diagnostic module helpers, `AcceptContext`, parser prelude types, and `DiagnosticOnMoveOnlyForAdt` under `MISPLACED_DIAGNOSTIC_ATTRIBUTES`.

## Integration points
The produced directive is consumed by later move-diagnostic code. Shared format parsing allows `{This}`, `{Self}`, and generic placeholders according to `Mode`.

## Risks
Target classification must match the set of ADTs expected by downstream diagnostics. Duplicate merge behavior can hide later messages/labels behind lints.

## Test/build signals
Cover feature gating, struct/enum/union acceptance, non-ADT misplaced lint, malformed list handling, allowed/disallowed placeholders, and duplicate attributes.
