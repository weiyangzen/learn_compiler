# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/semantics.rs

## Purpose
Parses `#[may_dangle]`, an unsafe-drop-check semantics marker.

## Important APIs/data structures
`MayDangleParser` implements `NoArgsAttributeParser` and creates `AttributeKind::MayDangle(span)`.

## Control flow
The shared no-args adapter validates argument absence and constructs the semantic marker with the attribute span.

## Dependencies
Uses the common parser prelude and currently allows all targets because detailed checking remains elsewhere.

## Integration points
Drop-check and variance/ownership analyses inspect `MayDangle` on generic parameters or related contexts.

## Risks
The parser-level all-target allowance means misplaced usage must be caught by later validation.

## Test/build signals
Cover accepted intended contexts, misplaced diagnostics from later passes, no-arg validation, duplicate behavior, and drop-check impact.
