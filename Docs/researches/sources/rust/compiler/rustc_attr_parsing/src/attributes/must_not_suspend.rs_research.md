# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/must_not_suspend.rs

## Purpose
Parses `#[must_not_suspend]` and optional reason text for types/traits that should not be held across suspension points.

## Important APIs/data structures
`MustNotSuspendParser` implements `SingleAttributeParser` and emits `AttributeKind::MustNotSupend { reason }`.

## Control flow
Conversion accepts no arguments or name-value string reasons. List form is rejected with `expected_nv_or_no_args`.

## Dependencies
Uses the shared parser prelude and allowed targets for structs, enums, unions, and traits.

## Integration points
The semantic marker is consumed by linting around async/generator suspension.

## Risks
The emitted variant name is spelled `MustNotSupend` in the code; downstream references must match the existing enum spelling.

## Test/build signals
Test no-arg and string reason forms, list rejection, target policy, duplicate behavior, and downstream lint visibility.
