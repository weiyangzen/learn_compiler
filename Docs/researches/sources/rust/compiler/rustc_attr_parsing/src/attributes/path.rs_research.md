# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/path.rs

## Purpose
Parses `#[path = "..."]` for module file path overrides.

## Important APIs/data structures
`PathParser` implements `SingleAttributeParser` and emits `AttributeKind::Path(Symbol)`.

## Control flow
Conversion requires name-value form and a string literal, then returns the path symbol. Duplicates warn and are future errors.

## Dependencies
Uses the shared parser prelude and target policy allowing modules while rejecting crate-level placement.

## Integration points
Module loading consumes this attribute to locate source files.

## Risks
The parser validates only syntactic string form; file existence and path resolution are handled later.

## Test/build signals
Test valid string paths, non-string/name-shape errors, duplicate warning/future-error behavior, module target acceptance, and crate-target rejection.
