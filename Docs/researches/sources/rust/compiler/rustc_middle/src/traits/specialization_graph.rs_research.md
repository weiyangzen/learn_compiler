# Research: sources/rust/compiler/rustc_middle/src/traits/specialization_graph.rs

## Purpose

`traits/specialization_graph.rs` defines the representation and lookup helpers for per-trait specialization graphs. The graph orders impls by specialization, supports overlap/coherence modes, and finds inherited associated item definitions.

## Important APIs/Data Structures

`Graph` stores `parent` links and grouped `children`. `OverlapMode` selects stable, negative-coherence, or strict overlap behavior. `Children` groups non-blanket impls by `SimplifiedType` and stores blanket impls separately. `Node` represents either an impl or the trait root. `Ancestors` iterates from a starting impl toward the trait. `LeafDef` reports the most specialized associated item definition and the node that finalized it. The public `ancestors` function validates graph availability and returns an iterator.

## Control Flow

`OverlapMode::get` checks feature flags and `#[rustc_strict_coherence]`, emitting an error if strict coherence is requested without negative coherence. `Ancestors::next` yields the current node, then follows the graph parent and converts the trait root into `Node::Trait`. `Node::item` resolves a trait item either directly from the trait or through `impl_item_implementor_ids`. `Ancestors::leaf_def` walks ancestors from most to least specialized, remembers the first finalizing node, and returns the first node that supplies the associated item.

## Dependencies

The file depends on `DefId` maps, attributes, coherence diagnostics, simplified self types, associated item metadata, `TyCtxt`, type error checks, and defaultness information.

## Integration Points

Specialization graph construction and coherence checking populate `Graph`. Trait item lookup, default item inheritance, and specialization-aware selection use `ancestors` and `leaf_def` to decide which associated item implementation applies.

## Risks

The graph currently models specialization as a tree, so assumptions about single parents are baked into lookup. Incorrect overlap mode selection can allow or reject impl combinations unsoundly. `leaf_def` depends on defaultness semantics; a wrong finalization decision can select an overridable default as final or miss inherited items.

## Test/Build Signals

Build signals include successful specialization graph query providers and associated item lookup. Test signals should cover specialization chains, default items inherited through impls, final vs default methods/types/consts, strict coherence feature gating, negative impl overlap behavior, blanket and non-blanket impl grouping, and graph-build error propagation.
