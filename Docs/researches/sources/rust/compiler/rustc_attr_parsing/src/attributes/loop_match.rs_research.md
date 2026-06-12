# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/loop_match.rs

## Purpose
Parses `#[loop_match]`, an internal no-argument marker for loop/match-related compiler behavior.

## Important APIs/data structures
`LoopMatchParser` implements `NoArgsAttributeParser`, uses path `sym::loop_match`, and creates `AttributeKind::LoopMatch`.

## Control flow
The shared no-args adapter performs all parsing and argument validation, then emits the marker attribute with the source span if valid.

## Dependencies
Uses only the common attribute parser prelude and target-checking definitions.

## Integration points
Downstream compiler passes inspect `AttributeKind::LoopMatch` after attribute collection.

## Risks
The parser has no local semantics beyond target policy, so regressions are likely to come from registration or downstream interpretation.

## Test/build signals
Check word-form acceptance, argument rejection, duplicate handling, target policy, and creation of `LoopMatch`.
