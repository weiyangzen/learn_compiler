# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/no_implicit_prelude.rs

## Purpose
Parses `#[no_implicit_prelude]`, disabling implicit prelude imports for modules or crates.

## Important APIs/data structures
`NoImplicitPreludeParser` implements `NoArgsAttributeParser`, warns on duplicates, and creates `AttributeKind::NoImplicitPrelude`.

## Control flow
All parsing is handled by the no-args adapter, which validates word form and emits the marker with the attribute span.

## Dependencies
Uses parser prelude, `AllowedTargets::AllowListWarnRest`, and target policies for modules and crates.

## Integration points
Name resolution reads this marker to adjust prelude injection.

## Risks
Because target policy is warn-rest, misplaced attributes may continue compiling while being ignored by later resolution.

## Test/build signals
Test crate/module acceptance, argument rejection, duplicate warning, and name-resolution behavior with prelude disabled.
