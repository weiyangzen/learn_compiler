# Research: sources/rust/compiler/rustc_resolve/src/late.rs

## Purpose

`late.rs` implements rustc's late name-resolution pass for the expanded AST. Its module comment defines the boundary: imports, macros, and the module graph have already been handled elsewhere, so this pass walks the fully expanded crate and resolves names in expressions, types, patterns, function signatures, trait and impl items, labels, lifetimes, anonymous constants, rustdoc links, and several diagnostic-only contexts.

The central entry point is `Resolver::late_resolve_crate`. It first runs `ItemInfoCollector` to precompute lifetime-generic counts and delegated function signatures, then constructs `LateResolutionVisitor` and walks the crate in DFS order. During that walk, it records results into resolver-owned maps such as partial resolutions, lifetime resolutions, trait candidate maps, doc-link resolution caches, delegation metadata, and lint buffers.

## Important APIs and Data Structures

- `LateResolutionVisitor<'a, 'ast, 'ra, 'tcx>` is the main AST visitor. It owns the current `ParentScope`, per-namespace rib stacks, label ribs, lifetime ribs, current trait reference, diagnostic metadata, rustdoc body-error suppression state, and lifetime-use tracking.
- `RibKind<'ra>` describes restrictions introduced by local scopes: normal blocks, module ribs, item and associated-item boundaries, function/coroutine barriers, constant contexts, macro definitions, const-param type contexts, inline-asm `sym` operands, and forward generic-parameter bans. `Rib<'ra, R = Res>` stores namespace bindings plus skipped-pattern-binding diagnostics for a single local scope.
- `LifetimeRibKind` mirrors the value/type rib mechanism for lifetime-specific semantics: generic binders, anonymous lifetime creation, elision to a known lifetime, elision failure, item barriers, const-param-type barriers, concrete anonymous const restrictions, impl-trait restrictions, and `'static` fallback/lints.
- `PathSource<'a, 'ast, 'ra>` classifies each resolution site. It chooses the namespace, decides whether unresolved associated segments can be deferred to type checking, describes the expected entity for diagnostics, validates the final `Res`, and maps failures to Rust error codes.
- `PatternBindings`, `PatBoundCtx`, `BindingInfo`, and `PatternSource` support hygienic pattern binding resolution, duplicate binding detection, or-pattern consistency, guard-pattern scoping, and never-pattern diagnostics.
- `AnonConstKind`, `ConstantHasGenerics`, `NoConstantGenericsReason`, and `IsRepeatExpr` encode where an anonymous constant came from and whether generic parameters are allowed there.
- `DiagMetadata<'ast>` is a state bundle for contextual suggestions: current item/function, trait object, impl items, let binding spans, if/assignment/range contexts, current pattern, associated type suggestions, impl-trait context, and accumulated lifetime-elision failures.
- `MaybeExported` provides a conservative exportedness predicate for deciding whether rustdoc links should be resolved under `ResolveDocLinks` modes.
- `ItemInfoCollector` is a preliminary visitor that records generic lifetime counts and function signature data before late resolution needs them.

## Control Flow

`late_resolve_crate` runs under the crate owner, walks the crate once with `ItemInfoCollector`, resolves crate-level doc links, then walks the crate with `LateResolutionVisitor`. After traversal, it emits buffered unused-label lints.

The visitor methods are mostly context shims around specialized helpers. `visit_item` switches owner, installs an item lifetime barrier, resets function-body error suppression, and dispatches to `resolve_item`. `resolve_item` handles each item kind: generic ribs around aliases/functions/ADTs/traits/impls, module-scope transitions for modules, constant/static ribs for constants, doc-link handling, use-tree future-proofing, macro-scope updates, and delegation resolution.

Function and closure handling flows through `visit_fn`, `resolve_fn_signature`, and `resolve_fn_params`. The pass creates function and label ribs, resolves generic parameters, resolves parameter patterns before parameter types, computes elision candidates, resolves return types with either a selected lifetime or an elision-failure rib, and then resolves the body with inferred elided lifetimes. Self-parameter elision is detected by scanning reference types that contain `Self`.

Path handling funnels through `smart_resolve_path` and `smart_resolve_path_fragment`. These convert AST paths to resolver segments, select a namespace from `PathSource`, call `resolve_qpath_anywhere`, validate whether the result is expected for the syntactic context, record `PartialRes`, resolve elided lifetimes in path segments, queue import suggestions/use injections, and lint unnecessary qualifications. Qualified paths like `<T as Trait>::Assoc` recurse to resolve the trait prefix and trait item prefix, leaving later associated segments for type checking when necessary.

Blocks move through `resolve_block`. If the block has an anonymous module in `block_map`, the visitor switches `parent_scope.module` and pushes block ribs in both value and type namespaces; otherwise it pushes a value block rib. `macro_rules!` items inside blocks also push macro-definition ribs for value and label lookup to preserve diagnostics and doc-link behavior.

Patterns are resolved in two passes. `resolve_pattern` first visits substructure so literal/path-like pieces are not captured by bindings from the same pattern, then `resolve_pattern_inner` decides whether identifiers are existing constants/variants or fresh local bindings. `fresh_binding` reuses bindings across or-pattern alternatives but reports duplicate product-pattern bindings. Afterward, `check_consistent_bindings` computes binding maps for or-patterns and never-patterns and reports missing or mode-inconsistent variables.

Expressions are resolved in `resolve_expr`. It records candidate traits for method/field syntax, resolves paths/struct literals/calls/loops/labels/let expressions/closures/repeats/const blocks/assignments/ranges, and creates temporary ribs where bindings should be local to a condition, arm, loop body, or recovered expression. Legacy const-generic call arguments are manually resolved as anonymous constants.

Lifetime resolution walks `lifetime_ribs` from innermost to outermost. Named lifetimes map to generic lifetime bindings unless stopped by item or const barriers. `'_` and elided references call `resolve_anonymous_lifetime`, which can create fresh lifetime params, resolve to `'static`, resolve to an existing elided lifetime, accumulate elision failures, or emit errors depending on the active rib. `resolve_elided_lifetimes_in_path` synthesizes lifetime resolutions for path segments whose definitions expect lifetimes but whose generic arguments omit them.

## Dependencies

This file depends heavily on rustc AST/HIR/session infrastructure:

- `rustc_ast` supplies AST node types and visitor traversal.
- `rustc_hir::def` and `rustc_hir::def_id` supply namespaces, `DefKind`, `Res`, `PartialRes`, lifetime resolution forms, and definition IDs.
- `rustc_middle` contributes type context data and delegation metadata.
- `rustc_errors`, `rustc_session::lint`, and the local `diagnostics` module provide diagnostics, lints, suggestions, and error codes.
- `rustc_span` supplies spans, symbols, identifiers, hygiene normalization, and keyword/symbol constants.
- Resolver-local types from `crate::{...}` provide the module graph, path resolver, owner switching, declarations, finalization stage, diagnostics, rustdoc helpers, and resolution errors.
- `FxHashMap`, `FxHashSet`, `FxIndexMap`, `UnordMap`, `UnordSet`, `SmallVec`, and `ThinVec` are used for deterministic or efficient compiler data structures.

## Integration Points

- `Resolver::late_resolve_crate` is the external integration point for the late pass.
- `Resolver::resolve_ident_in_lexical_scope`, `resolve_path_with_ribs`, `maybe_resolve_path`, `resolve_rustdoc_path`, `traits_in_scope`, `report_error`, and `record_partial_res` are the main resolver services consumed by the visitor.
- Resolution results are written to shared compiler maps: `partial_res_map`, `lifetimes_res_map`, `extra_lifetime_params_map`, `trait_map`, `trait_impls`, `delegation_infos`, `delegation_fn_sigs`, `doc_link_resolutions`, `doc_link_traits_in_scope`, `potentially_unnecessary_qualifications`, `label_res_map`, and lint/use-injection buffers.
- The pass coordinates with type checking by deliberately leaving some associated path segments unresolved through `PartialRes::with_unresolved_segments` when `PathSource::defer_to_typeck` permits it.
- Rustdoc integration is explicit: `resolve_doc_links` follows session `ResolveDocLinks` policy, skips non-exported items when configured, caches per-module doc link resolutions, records traits in scope for associated doc links, and suppresses function-body resolution errors for rustdoc `cfg` scenarios.
- HIR lowering depends on lifetime and anonymous-constant records produced here, including `LifetimeRes::ElidedAnchor`, fresh lifetime parameters, and error-tainted resolutions.

## Risks

- Rib ordering and push/pop balance are critical. Incorrect rib lifetimes can silently change lexical lookup, allow forbidden generic captures, or block valid names across item, function, block, macro, const, and module boundaries.
- Lifetime elision has many context-sensitive modes. Small changes can misplace fresh lifetime binders, produce duplicate lifetime records, lose elision diagnostics, or change async/function/impl-trait semantics.
- `PathSource` is a high-impact classifier. Misclassifying a path can resolve in the wrong namespace, choose the wrong error code, skip type-check deferral, fail to populate trait candidates, or record unusable partial resolutions.
- Anonymous const restrictions are feature-sensitive. The distinction between trivial const args, repeat expressions, enum discriminants, field defaults, inline consts, and generic-const feature gates is easy to regress.
- Pattern binding logic must preserve hygiene and or-pattern semantics. Reusing or-pattern bindings incorrectly or applying recovered `let` bindings as real locals can cascade into misleading later errors.
- Rustdoc link caches intentionally ignore some hygiene and macro-rules subtleties. The file notes this may be incorrect when multiple `macro_rules!` items with the same name appear in one module.
- Diagnostics are interwoven with resolution state. Context fields such as `in_range`, `current_trait_assoc_items`, `current_let_binding`, and `currently_processing_generic_args` must be restored precisely to avoid stale or misleading suggestions.

## Test and Build Signals

- This is a compiler-internal Rust source file; meaningful validation is a rustc build/check plus resolver UI tests rather than standalone unit tests.
- Useful targeted test areas include name resolution in expressions/types/patterns, trait and impl associated item membership, qpath resolution, generic parameter shadowing/default ordering, const generic arguments, anonymous constants, lifetime elision diagnostics, labels, rustdoc link resolution, and unused qualification lints.
- Existing `debug!`, `trace!`, and `#[instrument]` calls provide tracing signals for resolution flow through functions, blocks, path resolution, lifetime handling, and pattern resolution.
- Build failures are likely to surface quickly because this file touches many rustc internal APIs and records into typed maps. Behavioral regressions require UI-style compile-fail/pass tests because many paths intentionally produce diagnostics, lints, delayed suggestions, or partially unresolved results for later compiler stages.
