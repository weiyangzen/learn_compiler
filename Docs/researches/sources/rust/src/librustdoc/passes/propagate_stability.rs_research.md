# Research: sources/rust/src/librustdoc/passes/propagate_stability.rs

## Purpose
This pass propagates stability information from parent items to child items when the parent is more unstable or was stabilized later than the child.

## Important APIs/Data Structures
`PROPAGATE_STABILITY` describes the pass. `StabilityPropagator` stores the current parent `Option<Stability>` and the `DocContext`. `merge_stability` contains the core rule for choosing own versus parent stability.

## Control Flow
`propagate_stability` starts from the crate root stability and folds the clean crate. For each `ItemId::DefId`, the folder reads item stability, possible inline/reexport stability, and whether an inline item came from a glob export. It applies inheritance to item kinds that are lexically nested public documentation nodes, but deliberately avoids inheriting parent stability for impls, associated items, primitives, keywords, attributes, and placeholders. It sets `item.inner.stability`, recurses with that value as the parent, then restores the previous parent stability.

## Dependencies
The pass depends on rustc HIR stability types, `CRATE_DEF_ID`, clean `ItemKind`/`ItemId`, `DocFolder`, and `DocContext`.

## Integration Points
It runs after visibility stripping and before final linting in the default pass list. Renderers use the resulting clean-item stability metadata.

## Risks
Reexport handling is subtle: non-glob inline stability may combine `allowed_through_unstable_modules` from the original item with the inline source. Propagating to the wrong item kind can incorrectly mark accessible associated items as less stable.

## Test/Build Signals
No unit tests live here. Expected coverage is rustdoc UI/render tests for stability annotations and compiler build coverage.
