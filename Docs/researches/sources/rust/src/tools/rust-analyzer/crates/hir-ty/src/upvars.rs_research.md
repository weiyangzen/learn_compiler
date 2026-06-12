# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/upvars.rs

## Purpose

This file computes the local bindings captured by closures, called upvars. It returns a map from closure expression ids to sorted binding ids mentioned inside the closure body but owned outside that closure. The result is used by later inference and coercion code to reason about closure captures, including whether a closure is non-capturing.

## Important APIs and Data Structures

- `Upvars(Box<[BindingId]>)` stores sorted captured bindings for a closure.
- `UpvarsRef<'db>` is a lightweight sorted slice view with `contains`, `iter`, `is_empty`, and `empty`.
- `upvars_mentioned(db, owner)` dispatches by `ExpressionStoreOwnerId` and returns an optional map from `Expr::Closure` ids to `Upvars`.
- Tracked nested queries `signature_upvars_mentioned`, `body_upvars_mentioned`, and `variant_fields_upvars_mentioned` memoize results for signatures, bodies, and variant fields.
- `upvars_mentioned_impl` walks expression roots and builds the closure-to-upvars map.
- `resolve_maybe_upvar` resolves simple path expressions in value namespace and records local bindings from an outer owner.

## Control Flow

`upvars_mentioned` selects the appropriate salsa-tracked query for the expression owner. The implementation obtains the `ExpressionStore`, exits early when there are no expression roots, initializes the owner resolver, and walks each root expression.

Outside a closure, traversal recurses until it finds an `Expr::Closure`. For each closure, the walker enters `handle_expr_inside_closure`, scans the closure body, and records path expressions that resolve to local bindings not owned by the current closure. Nested closures are handled recursively: a nested closure gets its own `Upvars`, and any nested upvars not owned by the parent closure are propagated to the parent closure because the parent must capture values used by the nested closure.

Path resolution only considers bare plain or `self` paths with zero or one segment, updates the resolver to the expression's inner scope, resolves in value namespace with expression/path hygiene, inserts outer `LocalBinding`s, then resets resolver scope.

## Dependencies

The file depends on `hir_def` expression stores, expression ids, binding ids, owner ids, paths, resolvers, value namespace resolution, and variant/body/signature owner types. It uses `hir_expand::mod_path::PathKind`, `rustc_hash::FxHashMap` and `FxHashSet`, and the `HirDatabase`.

The test module depends on `TestDB`, fixture parsing, `Body::with_source_map`, `crate_def_map`, `expect_test`, `itertools::Itertools`, and source-map ranges to present captured bindings.

## Integration Points

- Closure inference can query captured bindings for capture kind and closure kind analysis.
- Coercion logic can use capture information to reject conversion of capturing closures to function pointers.
- Resolver/hygiene integration ensures macro-expanded or scoped paths are classified consistently with expression inference.
- Salsa tracked queries let signature, body, and variant-field owners reuse capture analysis incrementally.

## Risks

- The analysis is intentionally simple and tracks mentioned locals, not full capture places or capture modes.
- It only treats bare single-segment or `self` paths as possible locals; changes in path lowering may require matching updates.
- Nested closure propagation must avoid treating a binding owned by the parent closure as an upvar of that parent; the `binding_owner` filter is critical.
- Resolver scope guards must always be reset after path resolution.
- Sorted storage is required for binary-search `contains`; any unsorted construction would make lookup incorrect.

## Test/Build Signals

The in-file tests cover simple captures, nested closures, closure parameters versus outer locals, nested closure parameters, and `self` capture inside an impl method. The helper builds a fixture database, finds the single function under test, calls `upvars_mentioned`, maps bindings back to names and source ranges, sorts closures by range, and compares against `expect!`. Passing tests confirm basic upvar discovery and nested propagation. Build success also verifies salsa tracked query signatures and resolver APIs.
