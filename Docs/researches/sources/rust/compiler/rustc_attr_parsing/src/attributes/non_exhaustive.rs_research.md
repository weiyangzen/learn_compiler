# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/non_exhaustive.rs

## Purpose
Parses `#[non_exhaustive]` on enums, structs, and variants.

## Important APIs/data structures
`NonExhaustiveParser` implements `NoArgsAttributeParser`, warns on duplicates, and creates `AttributeKind::NonExhaustive`.

## Control flow
No local conversion logic exists beyond the shared no-args adapter. Target policy allows enum/struct/variant and warns on several misplaced targets.

## Dependencies
Uses `Target`, `AttributeKind`, spans/symbols, `OnDuplicate`, and target-checking policies directly.

## Integration points
Pattern matching, construction, and visibility checks later use the semantic marker.

## Risks
Incorrect target warnings can let an ignored marker appear in HIR attributes on unsupported nodes.

## Test/build signals
Cover valid enum/struct/variant usage, argument rejection, duplicates, and warnings for fields/arms/macros.
