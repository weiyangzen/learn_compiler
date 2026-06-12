# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/transparency.rs

## Purpose
Parses `#[rustc_macro_transparency = "..."]`, selecting hygiene transparency for macro definitions.

## Important APIs/data structures
`RustcMacroTransparencyParser` implements `SingleAttributeParser` and maps string values to `Transparency::{Transparent, SemiOpaque, Opaque}` before emitting `AttributeKind::RustcMacroTransparency`.

## Control flow
Conversion requires name-value form. Accepted string values are `transparent`, `semiopaque`, and `opaque`; any other string emits an expected-argument diagnostic. Duplicate attributes use a custom error spanning both old and new attributes.

## Dependencies
Uses `rustc_span::hygiene::Transparency`, parser prelude, and custom `OnDuplicate` behavior.

## Integration points
Macro expansion and hygiene use the resulting transparency setting for macro definitions.

## Risks
The values are string-based and must remain synchronized with hygiene semantics. Duplicate handling is hard error, not a warning.

## Test/build signals
Test all three values, invalid strings, non-string/name-shape errors, duplicate custom error spans, and macro-definition target enforcement.
