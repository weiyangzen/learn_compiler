# Research: sources/rust/src/librustdoc/passes/collect_trait_impls.rs

## Purpose

This pass collects trait implementations relevant to the documented crate. It builds local, external, primitive, synthetic auto-trait, and blanket impl items, filters irrelevant external impls, and appends the resulting impl items to the crate module for later cache/rendering stages.

## Important APIs and Data Structures

- `COLLECT_TRAIT_IMPLS` is the pass descriptor.
- `collect_trait_impls` is the main pass function.
- `SyntheticImplCollector` visits local structs/enums/unions and synthesizes auto/blanket impls.
- `ItemAndAliasCollector` records documented item IDs and type alias targets.
- `BadImplStripper` tracks documented primitives/items and decides whether an external impl should be retained.
- The pass uses `inline::build_impl`, `synthesize_auto_trait_and_blanket_impls`, `PrimitiveType`, and `Cache`.

## Control Flow

The pass exits early if compiler errors exist, because synthetic impl queries can crash after errors. It synthesizes impls for local ADTs, gathers documented items and aliases, builds external trait impls for all dependency crates, builds local trait impls while propagating inherited `doc(cfg)` attributes, collects primitive impls, and expands valid sets through `Deref` targets. External impls are then retained only when they apply to documented types/primitives, relevant traits, deref targets, or blanket impls. The final impl items are appended to the root module.

## Dependencies

The file depends on rustc `TyCtxt` trait impl queries, HIR attributes, def-id maps/sets, `clean` item/type structures, `DocContext`, `Cache`, and `DocVisitor`. It relies on helpers imported through `crate::clean::*`, including inline impl construction and synthetic impl generation.

## Integration Points

- Later cache population groups collected impls by type/trait for HTML and JSON renderers.
- `formats/mod.rs::Impl` wraps these impl items for cache/rendering use.
- Primitive documentation relies on primitive impl collection.
- `doc(cfg)` propagation for local impls affects displayed conditional docs.

## Risks

The pass is query-heavy and deliberately avoids running after errors. Filtering external impls is heuristic and includes special `Deref` traversal to avoid dropping useful target impls. Primitive blanket impl synthesis uses inherent impl blocks as a proxy source for type/param environment, which comments identify as a hack. Incorrect filtering can either omit visible impls or flood docs with irrelevant external impls.

## Test and Build Signals

Rustdoc tests for trait impl rendering, external impl visibility, primitive impls, blanket/auto impls, type aliases, `Deref` target impls, and `doc(cfg)` inheritance are important. Build errors catch rustc query/API changes. Performance profiling labels help monitor expensive impl collection stages.
