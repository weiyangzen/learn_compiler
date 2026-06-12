# Research: sources/rust/compiler/rustc_ty_utils/src/opaque_types.rs

## Purpose

`opaque_types.rs` computes which local opaque types are defined by a given item. It handles return-position impl Trait, async fn opaques, type alias impl Trait, impl-trait-in-associated-type, explicit `#[define_opaque]` attributes, and RPITIT lowering patterns.

## Important APIs and Data Structures

- `provide` installs `opaque_types_defined_by`.
- `OpaqueTypeCollector` implements both `sig_types::SpannedTypeVisitor` and `TypeVisitor`.
- `CollectionMode` selects `ImplTraitInAssocTypes`, `Taits`, or `RpitAndAsyncFnOnly`.
- Important methods include `visit_opaque_ty`, `collect_taits_declared_in_body`, `collect_taits_from_defines_attr`, and `visit_spanned`.
- Diagnostics use `DuplicateArg` and `NotParam` for invalid opaque generic arguments.

## Control Flow

The query creates a collector based on the item kind, processes `#[define_opaque]`, and walks the item signature via `sig_types::walk_types`. The visitor first descends into nested type structure, then handles local opaque aliases, transparent free aliases, associated type projections in the same impl, and RPITIT default-method projections.

When an opaque alias is accepted for the current collection mode, the collector records it, checks that parent generic arguments are unique generic params, and recursively visits explicit item bounds to find nested opaques. For function-like items and constants, it also scans the owned body for nested TAIT declarations. Closure, inline const, and synthetic coroutine body items inherit the parent's opaque definitions.

## Dependencies

This file depends on HIR visitors, opaque origin queries, item bounds, type-of and impl-trait-ref queries, signature walking from `sig_types`, generic-param uniqueness utilities, `FxHashSet`, and `TyCtxt` diagnostics.

## Integration Points

The result is used by type checking, opaque type definition/constraint collection, TAIT handling, RPIT/RPITIT lowering, and body analyses that need to know which hidden types an item is allowed to define.

## Risks

Collection modes are semantic gates; collecting too much can allow an item to define opaques outside its authority, while collecting too little causes missing hidden type definitions. Projection handling avoids general normalization and only supports carefully constrained same-impl cases. Recursive aliases require `seen` tracking. The generic argument uniqueness check is required for sound opaque captures.

## Test and Build Signals

Signals include passing tests for RPIT, async fn, TAIT, nested TAITs in bodies, `#[define_opaque]`, associated-type impl Trait, RPITIT default methods, duplicate/non-param opaque captures, and closure/inline-const inheritance of parent opaque definitions.
