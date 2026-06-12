# Research: sources/rust/compiler/rustc_middle/src/ty/assoc.rs

## Purpose

`ty/assoc.rs` defines associated item metadata for traits and impls. It records where associated functions, types, and constants live, how they map to trait items, and how callers look them up by name, kind, namespace, and hygiene.

## Important APIs/Data Structures

`AssocContainer` distinguishes trait items, inherent impl items, and trait impl items with a result pointing to the implemented trait item. `AssocItem` stores `def_id`, `AssocKind`, and container. `AssocTypeData` handles normal associated types and synthetic RPITIT associated types. `AssocKind` classifies const/fn/type items and stores names/self/type-const metadata. `AssocTag` is a fieldless kind tag. `AssocItems` wraps a sorted multi-map keyed by optional `Symbol`.

## Control Flow

`AssocItem` helpers derive names, idents, defaultness, trait-item mappings, visibility, containers, signatures, descriptions, namespaces, def kinds, and boolean predicates. RPITIT associated types have no public name and must use `opt_name`. `AssocItems::new` indexes items in definition order. Lookup first filters by unhashed symbol and kind/namespace, then performs hygienic comparison through `TyCtxt::hygienic_eq` when needed. `TyCtxt::associated_types_for_impl_traits_in_associated_fn` indexes synthetic associated types for return-position impl Trait in trait or impl functions.

## Dependencies

The file depends on HIR defaultness, definition kinds/namespaces, `DefId`, `Ident`, symbols, visibility, sorted multimaps, error handles, and `TyCtxt` queries for parent, associated items, signatures, type_of, hygiene, and RPITIT mappings.

## Integration Points

Associated item lookup is used by method resolution, trait selection, specialization, diagnostics, metadata, and RPITIT lowering. `specialization_graph::Node::item` consumes `AssocItem` to find trait item implementations. Dyn compatibility and trait object checks inspect associated item kind and type-const status.

## Risks

RPITIT items lack names, so callers that use `name()` can panic if they do not exclude synthetic items. Hygiene-insensitive lookup is suitable for diagnostics but not semantic resolution. Trait impl mappings can carry an `ErrorGuaranteed`, so callers must handle unresolved trait item IDs.

## Test/Build Signals

Build signals include associated item query providers and method resolution compiling. Test signals should cover inherent vs trait impl items, hygienic lookup across macros, duplicate names in different namespaces, associated const/type/function tags, RPITIT synthetic associated types, defaultness in traits and impls, and unresolved trait item diagnostics.
