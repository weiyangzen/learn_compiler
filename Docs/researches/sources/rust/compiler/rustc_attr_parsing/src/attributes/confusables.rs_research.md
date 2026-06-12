# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/confusables.rs

## Purpose
This file parses the internal `rustc_confusables` attribute, which lists names that should be treated as confusable for an inherent method.

## Important APIs and Data Structures
`ConfusablesParser` implements the general `AttributeParser` trait. It stores parsed `Symbol`s in a `ThinVec` and tracks the first attribute span. It finalizes to `AttributeKind::RustcConfusables { confusables }`.

## Control Flow
The accept mapping requires list syntax. Empty lists emit `EmptyConfusables`. Each mixed parameter must be a string literal; valid strings are pushed into the vector. Finalization returns `None` if no confusables were collected, otherwise returns the structured attribute kind.

## Dependencies
The file uses the parser prelude, `ThinVec` via that prelude, and `EmptyConfusables` from session diagnostics.

## Integration Points
Allowed targets are inherent methods only. Later method resolution or diagnostics can use the collected confusable symbol list.

## Risks
The stored `first_span` is set but not used in finalization in this source, so duplicate reporting relies on framework behavior or may be absent. The parser accepts any string value without validating identifier shape or uniqueness.

## Test/Build Signals
Tests should cover empty lists, non-string list entries, multiple strings, duplicate strings, target validation on inherent versus trait methods, and behavior with multiple `rustc_confusables` attributes.
