# Research: sources/rust/src/tools/clippy/clippy_lints/src/same_name_method.rs

## Purpose
Implements `SAME_NAME_METHOD`, a restriction lint for types that have an inherent method with the same name as a trait method implemented for the same type.

## Important APIs/Data Structures
`ExistingName` stores inherent method spans/HIR ids and trait method spans per type. The pass builds an `FxHashMap<Res, ExistingName>` keyed by the self type resolution.

## Control Flow
`check_crate_post` iterates free impl items. For trait impls, it records implemented methods and trait-required methods not explicitly implemented. For inherent impls, it compares method names against known trait method names and emits notes pointing to the trait method span.

## Dependencies
Uses rustc HIR free item traversal, associated items, trait references, definition kinds, symbols, spans, and Clippy diagnostics.

## Integration Points
Runs after crate traversal so it can compare all impl blocks together. It depends on rustc associated item queries for both traits and impls.

## Risks
Trait and inherent impl ordering is handled by a shared map, but duplicate notes may be simplified to the first trait span. Types must resolve to path self types; other self type forms are ignored.

## Test/Build Signals
Tests should cover trait impl before/after inherent impl, default trait methods not implemented, multiple traits with same names, non-path self types, associated non-functions, and duplicate inherent impls.
