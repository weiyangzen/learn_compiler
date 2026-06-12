# Research: sources/rust-clippy/clippy_lints/src/same_name_method.rs

## Purpose
This file implements `SAME_NAME_METHOD`, which reports types that have an inherent method with the same name as a trait method implemented for the same type.

## Important APIs/Data Structures
`ExistingName` stores inherent method spans/HIR ids and trait method spans keyed by `Symbol`. The pass builds a `FxHashMap<Res, ExistingName>` keyed by the self type resolution.

## Control Flow
`check_crate_post` iterates free items after the crate is checked. For each impl item, it resolves the self type and updates the map. Trait impls record methods implemented directly and methods present in the trait but not overridden. Inherent impls check each method name against recorded trait methods and emit a lint if a collision exists. Trait impls also check against previously seen inherent methods.

## Dependencies
It depends on rustc HIR item/impl/trait-ref structures, associated item iteration, def-kind resolution, symbols, ordered maps/sets, and span-note diagnostics.

## Integration Points
The lint runs at crate-post time because it needs a cross-impl view of all inherent and trait methods for a type.

## Risks
The implementation keys by resolved self type path and may miss complex self types outside the recognized path shape. It reports one trait span note even if multiple traits collide.

## Test/Build Signals
Tests should cover inherent-before-trait and trait-before-inherent order, default trait methods not overridden, multiple traits, non-path self types, generics, and unrelated types. Build risks include associated item APIs and HIR free item iteration.
