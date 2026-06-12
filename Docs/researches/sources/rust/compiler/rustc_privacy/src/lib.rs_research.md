# Research: sources/rust/compiler/rustc_privacy/src/lib.rs

## Purpose
This file implements rustc's privacy analysis: effective visibility computation, remaining name privacy checks, type privacy checks, and lints/errors for private items leaking through public interfaces. It installs query providers for `effective_visibilities`, `check_private_in_public`, and `check_mod_privacy`.

## Important APIs/data structures
`DefIdVisitor` and `DefIdVisitorSkeleton` provide reusable traversal over all definition IDs embedded in types, predicates, trait refs, aliases, opaque bounds, function signatures, constants, and projections. `VisibilityLike`, `FindMin`, and `DefIdsToImplsCollector` support impl visibility/reachability calculations. `EmbargoVisitor` owns the fixed-point effective visibility table and update queue. `NamePrivacyVisitor`, `TypePrivacyVisitor`, `SearchInterfaceForPrivateItemsVisitor`, `PrivateItemsInPublicInterfacesChecker`, and `TestReachabilityVisitor` implement the concrete diagnostics and lints.

## Control flow
`provide` registers the privacy queries. `effective_visibilities` seeds visibility from resolver results, optionally marks `impl Trait` underlying types as reachable, handles macro-reachable ADT fields, checks crate/foreign items, drains a queue of affected definitions, verifies invariants, and emits effective-visibility diagnostics for test attributes. `check_mod_privacy` first visits HIR item-like nodes for unresolved field privacy, then walks signatures and bodies for type privacy. `check_private_in_public` runs the public-interface checker over module items and foreign items in parallel.

## Dependencies
The file depends heavily on HIR, middle type context/query APIs, resolver effective visibility data, `rustc_ty_utils::sig_types`, lint infrastructure, diagnostic structs from the local `errors` module, and type visitor traits from `rustc_middle::ty`. `IndexSet`, `FxHashMap`, and `FxHashSet` back fixed-point worklists and impl correspondence maps.

## Integration points
The query provider functions are the main integration surface with rustc. Diagnostics integrate through `tcx.dcx()` and `tcx.emit_node_span_lint`. The type visitor skeleton is shared by reachability, type privacy, and private-interface checks so that changes to Rust type forms can be handled centrally.

## Risks
Privacy depends on exact traversal of all type components; missing a new `TyKind`, clause kind, or HIR form can create false negatives. Over-approximations around associated types, impl reachability, and `impl Trait` are explicitly documented and can produce false positives or pessimistic reachability. The fixed-point queue must enqueue parent impls/traits/ADTs correctly or effective visibility can be stale.

## Test/build signals
Compilation is a strong signal because exhaustive matches and `span_bug!` paths catch many unsupported variants. UI tests for private fields, private types in public interfaces, private bounds/interfaces lints, `unnameable_types`, exported private dependencies, `impl Trait`, trait impls, and effective visibility diagnostics should exercise this module.
