# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/must_use.rs

## Purpose
Parses `#[must_use]` with optional reason text for functions, types, traits, and related callable targets.

## Important APIs/data structures
`MustUseParser` implements `SingleAttributeParser` and returns `AttributeKind::MustUse { span, reason }`. Duplicates warn today and are future errors.

## Control flow
No-arg form stores no reason. Name-value form must be a string literal. List form is rejected with an expected name-value-or-no-args diagnostic.

## Dependencies
Uses shared parser prelude, target policies, and rustdoc/reference template metadata.

## Integration points
The marker feeds `unused_must_use` linting and return-position trait behavior.

## Risks
Allowed targets intentionally include traits for `impl Trait` return-position behavior; tightening placement could regress lint coverage.

## Test/build signals
Cover word and reason forms, bad list input, duplicate warnings/future-error diagnostics, allowed function/type/trait targets, and rejected where-predicate placement.
