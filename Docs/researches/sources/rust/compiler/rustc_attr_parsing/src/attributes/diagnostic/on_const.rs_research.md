# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/diagnostic/on_const.rs

## Purpose
Parses `#[diagnostic::on_const(...)]`, attaching custom diagnostics for const trait impl behavior.

## Important APIs/data structures
`OnConstParser` implements full `AttributeParser` because it stores a span and optional merged `Directive`. It emits `AttributeKind::OnConst { span, directive }`.

## Control flow
The accept closure exits early if `diagnostic_on_const` is not enabled. It records the attribute span, checks that the target is a trait impl, lints misplaced usage, parses list arguments with `Mode::DiagnosticOnConst`, builds a directive, and merges duplicates through `merge_directives`. `finalize` returns an attribute if the span was seen.

## Dependencies
Uses shared diagnostic parsing helpers, `Target`, `MISPLACED_DIAGNOSTIC_ATTRIBUTES`, and `DiagnosticOnConstOnlyForTraitImpls`.

## Integration points
Part of the diagnostic parser group; later const-trait diagnostics consume the produced directive.

## Risks
A FIXME notes non-constness is checked elsewhere because `Target` lacks constness. Feature gating relies on resolve also emitting unknown-attribute diagnostics.

## Test/build signals
Test feature-gated behavior, valid trait impl usage, misplaced target linting, list option validation, duplicate directive merging, and finalization with no parsed directive.
