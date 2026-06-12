# Research: sources/rust/compiler/rustc_resolve/src/effective_visibilities.rs

## Purpose

`effective_visibilities.rs` computes which local definitions and imports are effectively visible after accounting for nominal visibility, module privacy, reexports, and reachability through opaque macros. It fills `Resolver::effective_visibilities` for later compiler phases and returns ambiguous reexports that are visible enough to be reported.

## Important APIs and Data Structures

`ParentId<'ra>` models the parent context for visibility propagation. `ParentId::Def(LocalDefId)` represents direct containment under a definition and maps to `Level::Direct`; `ParentId::Import(Decl<'ra>)` represents propagation through an import chain and maps to `Level::Reexported`.

`EffectiveVisibilitiesVisitor<'a, 'ra, 'tcx>` is the main worker. It owns:

- `r`: mutable access to `Resolver`.
- `def_effective_visibilities`: `EffectiveVisibilities` keyed by `LocalDefId`.
- `import_effective_visibilities`: a parallel `EffectiveVisibilities<Decl<'ra>>` table for individual import declarations.
- `current_private_vis`: cached private visibility for the currently walked module.
- `macro_reachable`: pairs of module and defining module used to avoid revisiting macro-reachability propagation.
- `changed`: fixed-point loop flag.

Resolver helpers `private_vis_decl` and `private_vis_def` compute the private boundary for import declarations and definitions. `private_vis_def` carefully handles module items, where a module's own private boundary is its parent rather than itself.

## Control Flow

`compute_effective_visibilities` initializes the visitor, marks the crate root visible, seeds crate-root bindings, and repeatedly walks the AST while any update changes an effective visibility entry. Once the fixed point stabilizes, it installs `def_effective_visibilities` into `Resolver::effective_visibilities`.

The pass separately updates import `DefId`s after the visitor loop. During the walk, imports are tracked per declaration because multiple imports can map to the same `DefId`; after convergence, the maximum import effective visibility is folded back into the resolver's definition-keyed table. Ambiguous imports that are public at `Level::Reexported` are returned as `exported_ambiguities`.

`set_bindings_effective_visibilities` is the core propagation routine for a module. It iterates module name resolutions, follows each best declaration through chained imports, updates each import as reexported, and finally updates the underlying definition directly or reexported depending on the final parent context.

`may_update`, `effective_vis_or_private`, `update_import`, `update_def`, and `update_field` wrap `EffectiveVisibilities::update`. They avoid no-op updates where nominal or parent visibility is already equivalent to the private boundary, lazily cache private entries, and set `changed` only for real effective-visibility changes.

Macro reachability is handled by `update_reachability_from_macro`, `update_macro_reachable`, and `update_macro_reachable_def`. Opaque externally visible macros can make referenced items reachable even when those items are not public. The pass walks from the macro's module toward the crate root, records modules reachable through the macro's defining module, marks accessible definitions as `Level::Reachable`, recurses into accessible modules, and records reachable ADTs in `Resolver::macro_reachable_adts`.

The AST visitor handles item kinds selectively. Modules update their own bindings and then walk nested items with `current_private_vis` set to the module boundary. Enums update variant bindings and fields. Structs and unions update fields. Traits update associated bindings. Macro definitions trigger macro-reachability propagation. Impl items are skipped for later privacy handling because type information is needed, and macro calls are expected to have been expanded before this stage.

## Dependencies

This file depends on `rustc_ast` for crate/item traversal and attributes, `rustc_hir::def` and `def_id` for `DefKind`, `Res`, `LocalDefId`, and `CRATE_DEF_ID`, and `rustc_middle::middle::privacy` for `EffectiveVisibilities`, `EffectiveVisibility`, and visibility `Level`. It uses `rustc_middle::ty::Visibility` for nominal and private visibility comparisons, `rustc_span::sym` for macro-transparency attributes, `FxHashSet` for visited macro reachability pairs, and `tracing::info` to log the final visibility table.

Resolver-local dependencies are `Decl`, `DeclKind`, and `Resolver`, especially module lookup, resolution maps, declaration visibility, ambiguity metadata, `tcx` visibility queries, local parent queries, and macro-reachable ADT storage.

## Integration Points

The pass writes `Resolver::effective_visibilities`, which later privacy and diagnostic code reads to decide whether definitions are directly public, reexported, reachable, or private. It also updates effective visibility for import definitions after per-declaration import visibility has converged, preserving later consumers that only understand definition keys.

The returned ambiguous reexport set connects this computation to ambiguity diagnostics: ambiguity is only reported as exported when the ambiguous declaration is effectively public at the reexport level. Macro reachability integrates with later privacy checks through `Resolver::macro_reachable_adts`.

The visitor depends on earlier name resolution having populated module resolution tables and import source chains. It intentionally does not resolve impl visibility because impl privacy requires type context not available in this AST-only pass.

## Risks

The main correctness risk is fixed-point convergence over imports, reexports, and modules. Missing a `changed` update can leave visibility undercomputed, while incorrectly setting it for cache-only private entries could cause extra iterations. Import declarations require their own table; collapsing them too early would lose information when several declarations point to the same item.

Macro reachability is subtle because `Reachable` is weaker than `Public` and opaque macros can expose private implementation details transitively. The `macro_reachable` set prevents repeated recursion and must key by both reached module and macro defining module to preserve cases where accessibility differs by defining context.

Private visibility computation is sensitive for modules and block modules. `private_vis_def` must use the nearest non-block module and special-case module items so module visibility is bounded by the parent. Incorrect boundaries would misclassify private, crate-visible, and public items.

The visitor assumes macro calls and delegation macros no longer appear in the AST at this stage and panics if they do. Pipeline ordering changes would surface as ICEs here.

## Test and Build Signals

Useful tests are privacy and reexport UI tests covering public/private modules, glob reexports, ambiguous imports, crate-visible reexports, nested modules, public enum variants and fields, tuple/struct fields, trait associated items, and macro reachability through opaque macros. Tests should verify both later privacy behavior and ambiguity diagnostics because this pass drives both.

Build signals include successful type checking against `rustc_middle::middle::privacy` invariants and resolver APIs, plus tracing output stability only for debugging. Runtime regressions would usually appear as missing privacy errors, extra privacy errors, missed unused-import suppression for ambiguous globs, or exported ambiguity diagnostics changing unexpectedly.
