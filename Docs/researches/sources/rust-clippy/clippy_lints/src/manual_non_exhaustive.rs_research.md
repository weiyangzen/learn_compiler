# Research: sources/rust-clippy/clippy_lints/src/manual_non_exhaustive.rs

## Purpose
Implements `MANUAL_NON_EXHAUSTIVE`, detecting public types that manually emulate `#[non_exhaustive]` using private unit fields or hidden enum variants.

## Important APIs/Data Structures
`ManualNonExhaustive` stores MSRV, `constructed_enum_variants`, and `potential_enums`. `potential_enums` records enum id, hidden variant id, enum span, and variant span until crate-post validation.

## Control Flow
`check_item` first requires exported items and MSRV. For enums with more than one variant, it records exactly one doc-hidden unit variant when the enum is not already non-exhaustive. For structs, it lints exactly one private unit field among multiple fields and suggests adding `#[non_exhaustive]` plus removing the field. `check_expr` records constructed hidden enum variants. `check_crate_post` lints recorded enums only if the hidden variant was never constructed.

## Dependencies
Uses effective visibility, doc-hidden and non-exhaustive attributes, HIR item/variant/field data, `itertools::exactly_one`, local def ids, and MSRV.

## Integration Points
Late lint with item, expression, and crate-post hooks. It integrates with visibility and construction tracking to reduce false positives.

## Risks
The enum heuristic assumes a single hidden unit variant indicates non-exhaustiveness unless constructed. It may miss tuple or struct variants used for similar patterns.

## Test/Build Signals
Tests should cover exported/private items, already `#[non_exhaustive]` structs, hidden enum variant construction, tuple/unit structs, MSRV gating, and doc-hidden detection.
