# Research: sources/rust/src/tools/rust-analyzer/crates/hir/src/term_search.rs

## Purpose
This module is the top-level coordinator for HIR term search: given an expected `Type` and a semantic scope, it searches for expressions that can produce that type. It models the search as breadth-first expansion over reachable types, with configurable borrow-checking, result collapsing, and fuel limits.

## Important APIs/Data Structures
`TermSearchCtx<'a, 'db, DB>` carries `Semantics`, `SemanticsScope`, the goal type, and `TermSearchConfig`. `TermSearchConfig` exposes `enable_borrowcheck`, `many_alternatives_threshold`, and `fuel`, with conservative defaults. `LookupTable<'db>` maps reachable `Type` values to `AlternativeExprs`, tracks newly discovered types per `NewTypesKey`, and records a wishlist of searched-for but missing types. `AlternativeExprs` stores either a small set of `Expr` candidates or collapses to `Many`.

## Control Flow
`term_search` collects every `ScopeDef` visible at the target scope, including the current module. It initializes `LookupTable` with the goal in its wishlist and creates a fuel-decrementing `should_continue` closure. It first runs non-iterative tactics: `trivial`, `famous_types`, and `assoc_const`. It then loops while fuel remains and applies expansion tactics in order: data constructors, free functions, impl methods, struct projections, static impl methods, and tuple construction. Final results discard `Expr::Many` and are deduplicated.

## Dependencies
This file depends on `hir_ty::db::HirDatabase`, HIR scope/type wrappers from `crate`, `itertools::Itertools` for uniqueness, and `rustc_hash` collections. It delegates expression representation to `term_search::expr` and expansion behavior to `term_search::tactics`.

## Integration Points
Callers provide a `TermSearchCtx` from an IDE or HIR consumer that knows the current semantic scope and expected type. The returned `Expr` values are later rendered by `Expr::gen_source_code`, including path lookup and trait import awareness.

## Risks
The lookup table uses deep unification for lookup but exact type keys for insertion; this distinction is important because unification is not transitive. Fuel and `many_alternatives_threshold` prevent combinatorial explosion, but overly low values reduce useful suggestions. Tactic order affects which expressions are found before fuel exhaustion.

## Test/Build Signals
No local tests live in this file. Build coverage comes from the `hir` crate and any IDE feature tests that call term search. Runtime diagnostics include a tracing debug message when fuel is exhausted.
