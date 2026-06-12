# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/stability.rs

## Purpose
Parses staged API stability attributes: `stable`, `unstable`, const stability, default-body instability, `rustc_promotable`, `rustc_allowed_through_unstable_modules`, `rustc_const_stable_indirect`, and crate-level `unstable_removed`.

## Important APIs/data structures
`StabilityParser`, `BodyStabilityParser`, `ConstStabilityParser`, and `UnstableRemovedParser` implement stateful or combining parsers. Helpers `parse_stability`, `parse_unstability`, and `insert_value_into_option_or_error` build `StabilityLevel`, `StableSince`, `UnstableReason`, `PartialConstStability`, and `UnstableRemovedFeature`.

## Control flow
All staged API parsers reject use outside `staged_api`. Stable parsing requires `feature` and `since`, validates identifier-like features, and parses versions or `VERSION_PLACEHOLDER`. Unstable parsing requires `feature` and `issue`, parses optional reason/implied_by/old_name, rejects already accepted language features, and parses issue numbers. Finalizers check pairings such as allowed-through only with stable and promotable only with const stability.

## Dependencies
Uses rustc feature metadata (`ACCEPTED_LANG_FEATURES`), HIR stability types, generic parameter targets, `parse_version`, and stability diagnostics.

## Integration points
Library feature gating, stability checking, rustdoc, and compiler-internal staged API workflows consume these attributes.

## Risks
The duplicate stability check spans stable/unstable variants. Missing pairing checks or staged-api gating would affect standard library stability guarantees.

## Test/build signals
Cover staged-api rejection, stable/unstable required keys, invalid feature identifiers, invalid since/issue strings, duplicate stable/unstable attrs, const promotable pairing, allowed-through pairing, and unstable-removed required fields.
