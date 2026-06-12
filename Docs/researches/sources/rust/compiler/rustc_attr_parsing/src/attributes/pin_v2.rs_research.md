# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/pin_v2.rs

## Purpose
Parses the internal `#[pin_v2]` marker on ADTs.

## Important APIs/data structures
`PinV2Parser` implements `NoArgsAttributeParser` and creates `AttributeKind::PinV2`.

## Control flow
The no-args adapter validates word form and emits the marker for enum, struct, or union targets.

## Dependencies
Uses `Target`, `AttributeKind`, span/symbol types, and target checking.

## Integration points
Downstream type/trait or pinning analyses can inspect the marker on ADT definitions.

## Risks
The parser does not feature-gate locally; if the attribute is unstable, gating must occur in registration or later checks.

## Test/build signals
Cover ADT targets, argument rejection, duplicate behavior, and downstream recognition on each ADT kind.
