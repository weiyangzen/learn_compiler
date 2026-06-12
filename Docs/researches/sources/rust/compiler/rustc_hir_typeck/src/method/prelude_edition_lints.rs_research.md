# Research: sources/rust/compiler/rustc_hir_typeck/src/method/prelude_edition_lints.rs

## Purpose

`prelude_edition_lints.rs` emits future-compatibility lints for method and associated-function calls that may change meaning when Rust editions add traits or method-resolution behavior changes. It focuses on prelude collisions for Rust 2021 and Rust 2024, plus array and boxed-slice `into_iter` compatibility cases.

The file does not perform method lookup itself. It receives the already selected `Pick` and constructs machine-applicable or helpful disambiguation suggestions that preserve current behavior across edition changes.

## Important APIs and Data Structures

- `AmbiguousTraitMethodCall` is a diagnostic payload for dot-call cases where adding explicit receiver adjustments like `&`, `&mut`, deref, raw pointer cast, or `Pin` reborrow is enough to keep the current inherent/object method.
- `AmbiguousTraitMethod` is a diagnostic payload for trait method dot calls that should be rewritten into fully qualified syntax.
- `FnCtxt::lint_edition_dependent_dot_call` is called after normal dot-call probing and decides whether an edition collision lint applies.
- `FnCtxt::lint_fully_qualified_call_from_2018` warns about associated-function syntax that becomes ambiguous in Rust 2021 due to prelude additions.
- `trait_path_or_bare_name` and `trait_path` find a usable trait path for suggestions, preferring visible import names when available.
- `adjust_expr` reconstructs source text for the receiver with explicit deref/autoref/raw-pointer/pin adjustments based on the selected `Pick`.

## Control Flow

`lint_edition_dependent_dot_call` starts by matching the selected method name and edition. It handles:

- `try_into` before Rust 2021 through `RUST_2021_PRELUDE_COLLISIONS`.
- `poll` on `Pin<&mut _>` before Rust 2024 through `RUST_2024_PRELUDE_COLLISIONS`.
- `into_future` before Rust 2024 through `RUST_2024_PRELUDE_COLLISIONS`.
- `into_iter` for arrays before Rust 2021 through `ARRAY_INTO_ITER`.
- `into_iter` for boxed slices before Rust 2024 through `BOXED_SLICE_INTO_ITER`.

It returns early when the selected method comes from stable standard-library crates, because that is the method the new prelude behavior would select. It also returns early for inherent/object picks that are already unambiguously by-value with no autoderef/autoref, and for the special `&*` repetition avoidance case.

For inherent impl or object picks, the lint suggests wrapping the receiver with explicit adjustments so inherent resolution keeps winning. For trait picks, it suggests fully qualified trait-call syntax using `Trait::method(adjusted_self, args...)`, preserving turbofish arguments when present.

`lint_fully_qualified_call_from_2018` handles `Type::try_into`, `Type::try_from`, and `Type::from_iter` before Rust 2021. It ignores calls in Rust 2021 or later, standard-library picks, and inherent impl picks. For `from_iter`, it first checks whether the type may implement `FromIterator`; if not, no lint is emitted. The suggestion rewrites to `<SelfTy as Trait>::method`, filling placeholder generics for trait and ADT parameters when needed.

Trait path construction uses in-scope trait metadata. Single imports can provide a short alias, glob imports can fall back to the bare trait name, underscore-only imports force a full path reconstructed from the use item, and local declarations can use a bare name.

## Dependencies

This file depends on:

- `crate::method::probe::{Pick, PickKind, AutorefOrPtrAdjustment}` to understand what lookup selected and how the receiver was adjusted.
- `FnCtxt` for type context, source map access, trait implementation checks, lints, and trait path helpers.
- `rustc_lint` lints `ARRAY_INTO_ITER` and `BOXED_SLICE_INTO_ITER`.
- Builtin session lints `RUST_2021_PRELUDE_COLLISIONS` and `RUST_2024_PRELUDE_COLLISIONS`.
- `rustc_span` symbols such as `try_into`, `poll`, `into_future`, `into_iter`, `try_from`, `from_iter`, and `FromIterator`.
- `rustc_ast::join_path_idents` for reconstructing imported paths.
- HIR item/use metadata to determine how traits are in scope.

## Integration Points

`mod.rs::lookup_method` calls `lint_edition_dependent_dot_call` after a dot-call pick is selected and before confirmation. The lint therefore reflects the actual current-resolution winner.

`mod.rs::resolve_fully_qualified_call` calls `lint_fully_qualified_call_from_2018` after path-mode probing and before returning the associated item. This ties fully qualified syntax warnings to the selected trait or impl item.

The diagnostics use `tcx.emit_node_span_lint`, so they are attached to either the receiver, the whole call expression, or the fully qualified path expression depending on the rewrite style.

The suggestions depend on source snippets from spans. When snippets are available, suggestions are machine-applicable; when not, diagnostics fall back to help text with placeholders.

## Risks

The lint filters must mirror edition method-resolution changes exactly. Too broad a filter creates false future-compat warnings for common method names such as `poll`; too narrow a filter misses edition migration hazards.

Suggestion correctness depends on `Pick` adjustment data matching confirmation. If autoderef counts, autoref mutability, raw-pointer conversion, or pin reborrow representation changes, the generated receiver rewrite can become wrong.

Source-snippet based suggestions can be fragile around macros and expanded spans. The code checks ancestor spans and falls back when snippets are unavailable, but machine applicability depends on precise span containment.

Trait path reconstruction is heuristic. Imports through aliases, globs, underscore imports, or local trait declarations can change the most readable suggestion. Incorrect path choice could preserve type behavior poorly or fail to compile.

The `from_iter` filter uses `type_implements_trait(...).may_apply()` to avoid false positives. Changes in trait solving ambiguity can affect whether the lint is emitted.

## Test and Build Signals

Relevant tests should cover Rust 2018-to-2021 prelude collisions for `try_into`, `try_from`, and `from_iter`; array `into_iter` behavior before Rust 2021; Rust 2024 `poll`, `into_future`, and boxed-slice `into_iter`; inherent-vs-trait disambiguation; object picks; turbofish preservation; alias/glob/underscore trait imports; and macro span fallback behavior.

Exact diagnostic tests are important because most behavior in this file is lint wording, span placement, and suggestion applicability rather than type checking.

Build failures are likely if `PickKind`, `AutorefOrPtrAdjustment`, HIR use-item APIs, lint names, or edition-span helpers change.
