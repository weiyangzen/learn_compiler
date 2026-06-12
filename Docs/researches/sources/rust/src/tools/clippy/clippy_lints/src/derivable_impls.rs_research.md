# Research: sources/rust/src/tools/clippy/clippy_lints/src/derivable_impls.rs

## Purpose
This module implements `DERIVABLE_IMPLS`, a complexity lint that detects manual `Default` implementations equivalent to what `#[derive(Default)]` or `#[derive_const(Default)]` can generate.

## Important APIs/Data Structures
`DerivableImpls` stores the configured `Msrv`. Helper functions distinguish `Self` constructors, detect trait-object unsizing, choose the correct derive macro, check struct bodies, extract default enum variants, and check enum bodies.

## Control Flow
`check_item` matches non-derived, non-macro `impl Default` blocks with exactly one function item and no relevant attributes/docs. For structs, `check_struct` verifies the default body is a tuple, call, or struct expression whose fields are all default-equivalent and do not rely on unsizing coercions. For enums, `check_enum` recognizes an empty unit variant return and suggests adding `#[default]` when MSRV permits.

## Dependencies
The code relies on Clippy configuration/MSRV, rustc HIR item and body inspection, typeck adjustments, ADT metadata, `is_default_equivalent`, source indentation helpers, and feature flag `derive_const`.

## Integration Points
It integrates with the Default trait diagnostic item and Clippy's multipart suggestion system, replacing a whole impl with a derive attribute on the type and, for enums, a default-variant marker.

## Risks
Generic defaults are deliberately conservative because derive may add different bounds than a manual impl. Unsizing to trait objects, attributes/doc comments, const derive feature availability, non-empty enum variants, and defaulted generic arguments can all make a rewrite unsafe.

## Test/Build Signals
Tests should cover unit/tuple/field structs, generic and lifetime-only impls, trait-object fields, const default impls, enum default variants with MSRV gates, doc/attribute suppression, macro-generated code, and cases with non-default field expressions.
