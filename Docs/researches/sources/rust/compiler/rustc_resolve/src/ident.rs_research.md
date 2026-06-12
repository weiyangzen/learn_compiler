# Research: sources/rust/compiler/rustc_resolve/src/ident.rs

## Purpose

`ident.rs` implements the resolver's identifier and path lookup machinery. It answers questions such as "what declaration does this `Ident` name in this namespace?", "which scopes should be searched and in what order?", and "does a multi-segment path resolve to a module or to a non-module item?". The file is used by both import resolution and later name resolution, so many APIs support speculative lookup, final lookup with diagnostics and use marking, and cycle avoidance for imports.

The code covers lexical lookup through ribs, module lookup through local/external module resolution tables, prelude lookup, macro lookup, hygiene-aware parent traversal, ambiguity collection, privacy recording, and path walking. It does not define imports themselves, but it consumes `Import`, `NameResolution`, and `ImportSummary` from `imports.rs` when imported names can affect identifier results.

## Important APIs/Data Structures

`UsePrelude` is a small public enum used while visiting scopes to say whether implicit preludes should participate in a given lookup. It converts to `bool` and is passed into scope lookup to keep prelude decisions explicit.

`Shadowing` is a private enum with `Restricted` and `Unrestricted` modes. Restricted shadowing prevents weak names from glob imports or macro expansions from silently shadowing outer names during broader lexical searches; unrestricted mode is used for direct module-only lookup where normal module shadowing rules apply.

`Resolver::visit_scopes` is the central scope-order iterator. It computes the namespace and macro kind from `ScopeSet`, chooses the starting `Scope`, applies hygiene adjustments through `Macros20NormalizedSyntaxContext`, decides whether preludes are enabled, and calls a visitor for each searched scope until the visitor breaks or the scope chain ends.

`Resolver::resolve_ident_in_lexical_scope` is the main late-resolution entry point for a single identifier with ribs. It walks ribs from inner to outer, handles local variables and generic parameters, checks block item modules, switches to module resolution at module ribs, and validates rib results through `validate_res_from_ribs`.

`Resolver::resolve_ident_in_scope_set` and `resolve_ident_in_scope_set_inner` resolve an `Ident`/`IdentKey` across a `ScopeSet`. They coordinate scope iteration, determinacy, finalization, weak-result ambiguity detection, and import-aware ignore parameters.

`Resolver::resolve_ident_in_scope` performs a lookup in one concrete `Scope`: derive helpers, textual `macro_rules`, module non-globs, module globs, macro-use prelude, builtin attributes, extern prelude items and flags, tool prelude, standard-library prelude, and builtin primitive types.

`Resolver::resolve_ident_in_module` resolves a name relative to `ModuleOrUniformRoot`. It handles `self`, `super`, `crate`, `$crate`, 2015 path-root compatibility, open modules, extern prelude roots, and current-scope fallback.

`resolve_ident_in_module_non_globs_unadjusted` and `resolve_ident_in_module_globs_unadjusted` split module lookup into non-glob and glob phases. They read `NameResolution`, avoid import cycles through `try_borrow_mut_unchecked`, account for ignored declarations/imports, and return `Determined` or `Undetermined` depending on pending single imports, glob imports, and unexpanded macro invocations.

`finalize_module_binding` turns a speculative binding into a final use: it checks privacy, records privacy errors when requested, records actual use with `record_use`, and records macro-expanded `macro_export` access errors in unrestricted mode.

`validate_res_from_ribs` validates rib-local `Res` values against intervening rib kinds. It rejects invalid captures across function/item/constant boundaries, invalid uses in const contexts, const parameter restrictions, generic parameter use from outer items, and forward generic parameter uses.

`maybe_resolve_path`, `resolve_path`, and `resolve_path_with_ribs` are path-resolution entry points. The first is speculative, the second is finalizing, and the third is the shared segment walker that can also use ribs and diagnostic metadata.

## Control Flow

Identifier lookup starts by choosing a scope set, usually `ScopeSet::All(ns)`, `ScopeSet::Module(ns, module)`, `ScopeSet::ModuleAndExternPrelude`, `ScopeSet::ExternPrelude`, or `ScopeSet::Macro(kind)`. `visit_scopes` maps that to a deterministic search order. Type/value lookup starts in module non-globs, then module globs, then hygienic lexical parents, and eventually preludes or builtins. Macro lookup starts with derive helper scopes, then textual `macro_rules`, then module scopes, macro-use prelude, standard prelude, and builtin attributes.

For lexical late lookup, `resolve_ident_in_lexical_scope` first normalizes spans according to the namespace and hygiene model. It walks ribs from innermost outward. If it finds a rib binding, it validates the binding against outer ribs and returns a rib result. If it finds a block item rib, it checks the block module. If it reaches a module rib, it abandons local ribs and calls normal scope-set resolution from that module and its outer scopes.

Scope-set lookup keeps the innermost successful declarations in a small vector. If finalization is absent, or if the lookup is late and no import ambiguity diagnostics are needed, the first matching declaration is returned. During import-time finalization, weak inner matches are compared with later outer matches; `maybe_push_ambiguity` records errors for glob-vs-outer, macro-rules-vs-modularized, builtin attribute, derive helper, and expansion-order ambiguities.

Direct module lookup resolves special roots before consulting tables. For `ModuleOrUniformRoot::Module`, `self` and `super` are handled specially in type namespace, then the identifier is hygiene-adjusted against the module expansion and resolved using a module-only scope set. `ExternPrelude` resolves only type names. `CurrentScope` handles root keywords, then falls back to full lexical scope lookup.

Non-glob module lookup reads the `NameResolution` for `(IdentKey, Namespace)`. A present accessible `non_glob_decl` is determined. If none exists in a local module, pending single imports and unexpanded invocations can make the answer undetermined. Glob lookup follows a similar pattern but uses `glob_decl`, treats determined glob declarations differently from still-shadowable ones, and scans source glob imports to decide whether a missing name can still appear later.

Path resolution in `resolve_path_with_ribs` walks segments left to right. Intermediate segments are resolved in type namespace because they must name modules or module-like items. The first segment can establish roots such as `self`, `super`, `crate`, `$crate`, extern prelude, or current scope. Each resolved binding is classified as an open module, normal module, tool module, error, or non-module item. Final item paths return `PathResult::NonModule`; import module paths return `PathResult::Module`; unresolved speculative paths can return `PathResult::Indeterminate`; final unresolved paths return structured failed results with diagnostic closures.

## Dependencies

This file depends heavily on `rustc_hir::def` for `DefKind`, `Namespace`, `PartialRes`, and `Res`-adjacent structures; `rustc_span` for `Ident`, `Span`, hygiene context, keywords, symbols, and edition checks; `rustc_session` for feature gates and lints; and resolver-local types from the crate root such as `Resolver`, `CmResolver`, `Decl`, `DeclKind`, `Scope`, `ScopeSet`, `ParentScope`, `Module`, `ModuleOrUniformRoot`, `PathResult`, `Finalize`, and `Determinacy`.

It imports `Import` and `NameResolution` from `crate::imports`, and it relies on `ImportKind` and `ImportSummary` from the crate root for import-specific ambiguity and visibility behavior. It also uses `crate::late::Rib`, `RibKind`, `PathSource`, and diagnostic metadata for late resolution, plus `crate::macros::MacroRulesScope` and macro sub-namespace matching for macro lookup.

## Integration Points

Import resolution calls `maybe_resolve_path`, `resolve_path`, `maybe_resolve_ident_in_module`, and `resolve_ident_in_module` to discover import prefixes and imported names. The ignore parameters (`ignore_decl`, `ignore_import`) prevent self-confirming resolutions while validating imports.

Late name resolution calls `resolve_ident_in_lexical_scope` and `resolve_path_with_ribs` with rib stacks to resolve local variables, generic parameters, items, and paths in expressions/types. Finalization data controls whether uses are recorded and diagnostics are emitted.

Module and glob import propagation depend on `NameResolution` state that is produced and updated elsewhere. This file interprets `non_glob_decl`, `glob_decl`, and `single_imports` to decide whether a name is determined, inaccessible, or blocked on pending imports/macros.

Diagnostic integration appears through `privacy_errors`, `ambiguity_errors`, `macro_expanded_macro_export_errors`, feature errors for unstable primitive types and trait associated item imports, delayed bugs for impossible states, and lints such as proc-macro derive resolution fallback.

Metadata integration occurs through `record_partial_res` while resolving path segments, and through module-child export data indirectly because path and identifier resolution determine which `Decl` and `Res` values downstream compilation sees.

## Risks

Determinacy is subtle. Returning `Determined` when a future import or macro expansion could still define a name can freeze an incorrect failure; returning `Undetermined` too often can stall import or macro resolution. The split between `ControlFlow::Break` and `ControlFlow::Continue` is especially important because one blocks outer-scope fallback while the other allows ambiguity-sensitive fallback.

Hygiene adjustments are central to correctness. `normalize_to_macro_rules`, `normalize_to_macros_2_0`, `remove_mark`, `glob_adjust`, `reverse_glob_adjust`, and expansion-definition-scope changes all affect which scope is searched. Small changes can alter macro compatibility, especially for derive helpers, `$crate`, 2015 path roots, and macro-generated modules.

Weak binding ambiguity handling intentionally preserves compatibility hacks. The file contains special cases for extern prelude flag/item interactions, same-module non-glob/glob interactions, panic macro ambiguity in editions through 2024, and proc-macro derive fallback. Simplifying these paths can break accepted code or alter diagnostics.

Import-cycle avoidance depends on borrowing discipline. The module lookup helpers use `try_borrow_mut_unchecked` to avoid infinite recursion when imports refer to each other. Replacing that with ordinary immutable access could make cyclic imports stack-overflow instead of producing a deterministic failure.

Privacy and use recording are tied to finalization. Calling finalizing APIs during speculative resolution can emit premature diagnostics or mark names as used. Conversely, speculative calls during final resolution can miss privacy errors, unused-import suppression, or partial-resolution map entries.

## Test/Build Signals

Useful compile-test coverage should include lexical shadowing between block items and locals; generic/type/const parameter rib restrictions; use of locals in const contexts; `self`, `super`, `crate`, `$crate`, and `::` roots across editions; macro-rules versus path-based macro resolution; derive helper lookup and derive fallback linting; glob import ambiguity; privacy errors through paths; and builtin `f16`/`f128` feature gating.

Import-specific signals should include cyclic single imports, pending glob imports with unexpanded macros, private imports shadowing public glob imports, macro-expanded `macro_export` access, and consistency between speculative import resolution and final import resolution.

Build-time signals are ordinary Rust compiler crate builds plus resolver UI tests. Since this file affects compiler name resolution, expected stderr diagnostics, lints, and edition-specific behavior are as important as successful builds.
