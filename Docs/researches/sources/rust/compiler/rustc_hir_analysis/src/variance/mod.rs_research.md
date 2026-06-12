# Research: sources/rust/compiler/rustc_hir_analysis/src/variance/mod.rs

## Purpose

This file is the public coordinator for HIR analysis variance inference. It wires together term creation, constraint gathering, and solving for crate-wide variance data, and it provides the `variances_of` query behavior for items whose generic parameter variance can be inferred or specially derived.

## Important APIs and Data Structures

- `crate_variances(tcx, ()) -> CrateVariancesMap<'_>` builds the arena, determines inference terms, gathers constraints, and delegates solving.
- `variances_of(tcx, item_def_id) -> &[ty::Variance]` is the query-facing dispatcher for functions, ADTs, constructors, lazy type aliases, associated RPITIT items, and opaque types.
- `ForceCaptureTraitArgs` controls whether opaque variance should treat trait arguments as force-captured in RPITIT contexts.
- `variance_of_opaque` computes special-case variance for opaque types, where type and const parameters start invariant while unused parent lifetimes may become bivariant.
- `OpaqueTypeLifetimeCollector` implements `TypeVisitor` and marks early-bound lifetime parameters invariant when explicit opaque bounds actually mention them.

## Control Flow

The crate-wide path starts in `crate_variances`: allocate a `DroplessArena`, create a `TermsContext`, feed it into constraint collection, then solve into a `CrateVariancesMap`. The item query path first rejects items with no generics, then returns entries from `tcx.crate_variances(())` for regular inferred items. Opaque types bypass the crate map and are analyzed from explicit item bounds.

For opaque types, `variance_of_opaque` initializes all generics invariant, walks parent generics to mark eligible lifetime params bivariant, then visits explicit item bounds instantiated with identity args. Trait and projection clauses intentionally skip the self opaque argument at the outermost level but visit nested occurrences and associated terms so recursive mentions still constrain lifetimes.

## Dependencies

The file depends on `rustc_middle::ty` query and visitor infrastructure, HIR opaque origin data, `DefKind` classification, `CrateVariancesMap`, `GenericArgs`, arena allocation, `itertools::Itertools::zip_eq`, and sibling modules `terms`, `constraints`, `solve`, and `dump`.

## Integration Points

`crate_variances` integrates with the rustc query system as the crate-level result consumed by `variances_of`. `variances_of` is used by later type system operations that need variance for generic arguments. The opaque-type branch integrates with RPIT and RPITIT handling by inspecting `OpaqueTyOrigin` and `ImplTraitInTraitData`.

## Risks

Incorrect item classification can either miss variance inference or call `span_bug!` for valid queries. Opaque variance is subtle: skipping the outermost self argument avoids over-constraining recursive opaque bounds, but skipping too much would allow hidden types to capture lifetimes that are not actually permitted. RPITIT handling depends on correctly identifying trait parent generics when `ForceCaptureTraitArgs::Yes` is active.

## Test/Build Signals

Useful signals include successful `rustc_hir_analysis` builds, variance tests involving structs/enums/functions/lazy aliases, RPIT and RPITIT lifetime capture tests, and debug traces from the `instrument` annotations showing expected explicit-bound visitation. ICEs from the final `span_bug!` indicate an unsupported `DefKind` reached the query.
