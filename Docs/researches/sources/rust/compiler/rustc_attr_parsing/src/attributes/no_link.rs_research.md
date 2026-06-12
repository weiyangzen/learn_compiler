# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/no_link.rs

## Purpose
Parses `#[no_link]`, controlling extern crate linking behavior.

## Important APIs/data structures
`NoLinkParser` implements `NoArgsAttributeParser`, warns on duplicates, and creates `AttributeKind::NoLink`.

## Control flow
The shared no-args adapter validates that no arguments are present and constructs the marker attribute.

## Dependencies
Uses the common parser prelude and target policies allowing extern crates while warning on some misplaced legacy targets.

## Integration points
The linker/crate-loading pipeline can inspect `AttributeKind::NoLink` for extern crate items.

## Risks
Warned legacy targets still parse to a marker, so later code must ignore irrelevant placements.

## Test/build signals
Cover extern-crate use, arguments rejection, duplicate warning, and warned non-extern targets.
