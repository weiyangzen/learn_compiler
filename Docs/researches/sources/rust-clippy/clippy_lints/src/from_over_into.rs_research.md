# Research: sources/rust-clippy/clippy_lints/src/from_over_into.rs

## Purpose

`from_over_into.rs` warns on local `impl Into<T> for U` blocks and suggests implementing `From<U> for T` instead, because `From` provides the corresponding `Into` implementation.

## Important APIs/Data Structures

The pass is `FromOverInto` with an MSRV field. Key helpers are `has_blanket_from_impl`, `convert_to_from`, and the `SelfFinder` HIR visitor that collects `Self` and `self` occurrences while rejecting expansions and local bindings named `val`.

## Control Flow

`check_item` matches local impl items with a single `into` method, confirms the trait is diagnostic `Into`, rejects opaque target types, checks MSRV for rebalanced coherence, and avoids conflicts with blanket `From` impls. It then emits a multipart suggestion that rewrites trait name, target/self types, method name, parameter binding, return type, and body references from `self` to `val` where safe.

## Dependencies

Dependencies include Clippy config/MSRV, macro locality checks, rustc HIR impl/type nodes, trait references, `MaybeResPath`, source-text access, and HIR visitor machinery with `OnlyBodies`.

## Integration Points

The lint integrates with Rust coherence/orphan-rule behavior through MSRV and blanket-impl checks. It is a public style lint in the conversion lint family and relies on diagnostic items for `Into` and `From`.

## Risks

Suggestion risk is high around self aliases, generic types, macro-expanded spans, existing `val` bindings, non-path `Self` substitutions, and blanket impl conflicts. The code returns help-only diagnostics when a safe automatic conversion cannot be built.

## Test/Build Signals

Tests should cover simple conversions, foreign target help, generic impls, `Self` in method bodies, existing `val`, macro expansions, opaque types, blanket `From` conflicts, MSRV gating, and machine-applicable suggestions.
