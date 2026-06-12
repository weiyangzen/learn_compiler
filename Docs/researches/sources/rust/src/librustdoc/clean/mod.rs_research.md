# Research: sources/rust/src/librustdoc/clean/mod.rs

## Purpose

`clean/mod.rs` is the main conversion layer from compiler representations into rustdoc's cleaned AST. It accepts local HIR items, inlined re-exports, foreign items, and cross-crate `rustc_middle::ty` data, then produces `clean::Item`, `clean::Type`, `clean::Generics`, `clean::WherePredicate`, and related structures defined in `clean/types.rs`.

The file is deliberately split between two cleaning families. HIR cleaning preserves source-like syntax for local crate items, while middle-type cleaning reconstructs source-facing syntax from type-system data for inlined external items, blanket impls, auto traits, and trait-solver output. Both paths converge on the same cleaned AST consumed by HTML and JSON rustdoc backends.

## Important APIs and Data Structures

Important entry points include `clean_doc_module`, `clean_maybe_renamed_item`, `clean_maybe_renamed_foreign_item`, `clean_ty`, `clean_middle_ty`, `clean_generics`, `clean_ty_generics`, `clean_impl_item`, and `clean_middle_assoc_item`.

`clean_doc_module` builds a module `Item` from `visit_ast::Module`, collecting foreign items, submodules, normal items, non-glob imports, inlined foreigns, and glob imports. It tracks inserted `(ItemType, Symbol)` pairs to avoid duplicate visible items and to give non-imported items priority over glob imports.

`generate_item_with_correct_attrs` constructs the final `Item` while merging attributes from target items and re-export chains. It understands `#[doc(inline)]`, `#[doc(no_inline)]`, `#[doc(hidden)]`, glob imports, and macro re-export inlining. It also records the first import statement in `inline_stmt_id` for later cfg and visibility processing.

Generic-related APIs include `clean_generic_bound`, `clean_generics`, `clean_ty_generics_inner`, `clean_where_predicate`, `clean_predicate`, `clean_projection`, `clean_projection_predicate`, and `clean_bound_vars`. They convert HIR and middle predicates into `GenericBound`, `Generics`, and `WherePredicate`, while feeding `simplify` to remove implicit `Sized`, add `?Sized`, and merge associated-type equality predicates into trait bounds where possible.

Type-related APIs include `clean_ty`, `clean_qpath`, `maybe_expand_private_type_alias`, `clean_middle_ty`, `clean_middle_opaque_bounds`, `clean_trait_object_lifetime_bound`, and `normalize`. `clean_ty` handles source HIR types such as refs, arrays, tuples, opaque `impl Trait`, trait objects, function pointers, unsafe binders, and paths. `clean_middle_ty` handles type-system forms such as ADTs, dynamic trait objects, projections, free/inherent/opaque aliases, parameters, and primitive types.

Item-related APIs include `clean_trait_item`, `clean_impl_item`, `clean_middle_assoc_item`, `clean_variant_def`, `clean_variant_def_with_args`, `clean_field`, `clean_impl`, `clean_extern_crate`, `clean_use_statement`, and `clean_use_statement_inner`. These functions translate language items into the cleaned `ItemKind` variants used by downstream passes and renderers.

## Control Flow

Module cleaning starts in `clean_doc_module`. Foreign items and nested modules are cleaned first, then ordinary non-glob items, inlined foreign re-exports, and finally glob imports. This ordering allows the duplicate tracking set to suppress imported names when a local item with the same namespace and name already exists.

Item cleaning dispatches through `clean_maybe_renamed_item`. `impl` and `use` items are special because they can produce multiple cleaned items or placeholder items. Other HIR item kinds are mapped to `ItemKind`: statics, consts, type aliases, enums, trait aliases, unions, structs, macros, functions/proc macros, traits, and extern crates.

Function cleaning runs through `clean_function`: generics are cleaned before parameters so `impl Trait` synthetic parameters can be resolved correctly, then parameters are gathered either from the body patterns or from explicit identifier lists. Return types are converted by `clean_fn_decl_with_params`, with async functions desugared from `impl Future<Output = T>` back into `T`.

Type cleaning has two main paths. `clean_ty` handles local HIR and preserves syntax where available. `clean_middle_ty` handles type-system values, optionally normalizing projections first, then mapping each `ty::TyKind` to a `clean::Type`. Both paths recursively clean nested type, generic, lifetime, const, and associated item structures.

Re-export cleaning flows through `clean_use_statement_inner`. It ignores compiler-injected std imports and uninteresting resolutions, computes whether inlining is denied, attempts explicit or implicit inlining through `inline::try_inline`/`try_inline_glob`, and otherwise emits an `ImportItem`. Inlined imports also get a hidden import item to preserve import metadata.

Associated item cleaning diverges by source. Local HIR trait/impl items use `clean_trait_item` and `clean_impl_item`. Cross-crate associated items use `clean_middle_assoc_item`, which reconstructs consts, methods, and associated types from metadata and performs extra moves of likely parameter-attached or associated-type-attached bounds.

## Dependencies

This file depends heavily on rustc internals: `rustc_hir`, `rustc_middle::ty`, `rustc_span`, `rustc_trait_selection`, `rustc_hir_analysis`, metadata re-export data, and diagnostics. It uses `DocContext` for compiler context, parameter environments, caches, current alias recursion tracking, output mode checks, and `impl Trait` bound storage.

Internal rustdoc dependencies include `clean::types`, `clean::simplify`, `clean::inline`, `clean::utils`, `clean::cfg`, `formats::item_type::ItemType`, and `visit_ast`. Several important helpers, including macro source display, const printing, use-source resolution, impl-trait context entry, and deref-target impl inlining, are imported from `utils` and are treated here as external dependencies because they are outside the listed source files.

`render_macro_matchers` is part of the module and is used indirectly for macro declaration source formatting through utilities. `simplify` is called to canonicalize where clauses and sized bounds after the raw HIR or middle predicates have been translated.

## Integration Points

The output of this file is the cleaned AST rooted at a `clean::Crate`/module `Item`. Later rustdoc passes consume these `Item`s to strip hidden/private content, propagate stability, collect intra-doc links, compute doc cfg, and render HTML or JSON.

Inlining is a major integration point. The `inline` module supplies external item reconstruction and fully qualified name recording; this file decides when to call it and how to merge attributes from the re-export chain.

The trait solver and metadata integrate through `clean_middle_ty`, `clean_ty_generics_inner`, `clean_predicate`, and `clean_middle_assoc_item`. These functions allow rustdoc to document items not represented as local HIR while preserving a source-like syntax.

The `DocContext` cache integrates with type resolution, primitive locations, private alias expansion, current alias recursion prevention, parameter substitution, `impl Trait` bound replacement, and rendering-specific output decisions such as JSON disabling import inlining.

## Risks

Attribute merging for re-exports is subtle. Incorrect handling of `doc(hidden)`, `doc(inline)`, `doc(no_inline)`, `cfg`, aliases, and intermediate hidden re-exports can expose hidden documentation, lose cfg information, or duplicate docs.

Generic reconstruction is lossy when starting from `rustc_middle::ty`. Associated-type equalities, implicit `Sized`, `?Sized`, return type notation, parenthesized `Fn` syntax, and synthetic `impl Trait` parameters all require heuristics. Changes to compiler predicate encoding can break rustdoc output without obvious type-checking failures.

Normalization is optional and controlled by `normalize_docs`. It can improve projection rendering but may change output or fail, so callers must tolerate both normalized and unnormalized paths.

Private type alias expansion and opaque type cleaning use recursion guards. Bugs here can cause infinite recursion, incorrect alias display, or expansion of aliases that should remain visible as aliases.

Import ordering and duplicate suppression affect public API presentation. The intentional priority of local items over glob imports depends on the current traversal order and `(ItemType, Symbol)` tracking.

Several middle-type variants panic if they reach rustdoc (`Closure`, `Coroutine`, `Infer`, placeholders, etc.). That is acceptable only if upstream rustdoc callers never pass those kinds into these cleaning paths.

## Test and Build Signals

This file has no local unit-test module in the listed file, but it is exercised by rustdoc UI tests, compiletest output comparisons, and rustdoc JSON/HTML generation tests across the Rust tree.

Relevant build signals include successful compilation of `rustdoc`, absence of internal compiler errors during `rustdoc` runs, stable rendered signatures for generics/types/impls/imports, and no regressions in tests covering re-exports, `impl Trait`, async function signatures, associated type constraints, trait objects, private aliases, and `doc(cfg)`/`doc(hidden)` behavior.

