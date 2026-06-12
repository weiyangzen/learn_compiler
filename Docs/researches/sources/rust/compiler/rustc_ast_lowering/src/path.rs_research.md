# Research: sources/rust/compiler/rustc_ast_lowering/src/path.rs

## Purpose

`path.rs` lowers AST paths and path generic arguments into HIR `QPath`, `Path`, `UsePath`, `PathSegment`, `GenericArgs`, and associated item constraints. It handles qualified paths, type-relative projections, elided lifetimes in paths, parenthesized function-trait sugar, return type notation diagnostics, async function trait remapping, and associated type equality bindings.

## Important APIs and Data Structures

- `LoweringContext::lower_qpath()` is the main path lowering entry point for expression, type, trait, and pattern contexts.
- `lower_use_path()` builds HIR import paths with per-namespace resolution.
- `lower_path_segment()` lowers one `PathSegment`, including explicit, inferred, angle-bracketed, parenthesized, and return-type-notation generic arguments.
- `maybe_insert_elided_lifetimes_in_path()` inserts resolver-provided hidden lifetimes into generic arguments.
- `lower_angle_bracketed_parameter_data()` lowers `AngleBracketedArgs` into `GenericArgsCtor` plus an inference flag.
- `lower_parenthesized_parameter_data()` converts `Fn(A, B) -> C` sugar into tuple input generic args plus an `Output = C` associated type constraint.
- `assoc_ty_binding()` constructs a HIR associated item equality constraint.
- `map_trait_to_async_trait()` maps `Fn`, `FnMut`, and `FnOnce` trait def ids to async function trait lang items when a bound is written with `async`.

## Control Flow

`lower_qpath()` starts by lowering optional `QSelf` type syntax and fetching the resolver `PartialRes` for the whole AST path. The base resolution becomes the HIR path resolution, while the number of unresolved segments decides where associated projections begin.

If a trait bound modifier includes `async`, the base trait resolution is remapped from a sync function trait to the corresponding async function trait lang item. Async function trait paths also get an internal feature allow-list attached to bound-modifier desugaring spans.

The base resolved prefix is lowered into a `hir::Path`. For each prefix segment, `lower_qpath()` selects parameter and generic-argument modes based on qualified-path position, base resolution, parenthesized trait sugar, associated function return type notation, and error recovery. `impl Trait` is only allowed through the caller-supplied context on the final path segment; earlier segments force path-position disallowance.

If all segments are resolved, `lower_qpath()` returns `QPath::Resolved(qself, path)`. If unresolved projection segments remain, it creates an initial type from the base path or explicit `QSelf`, then wraps each associated type extension as nested `TyKind::Path(QPath::TypeRelative(...))` until the final segment becomes the returned type-relative path.

`lower_path_segment()` lowers generic syntax. Angle-bracketed arguments become ordinary generic args and associated constraints. Parenthesized arguments either become return type notation markers, function-trait sugar, or diagnostics with angle-bracket suggestions, depending on `GenericArgsMode`. Missing generic args in optional parameter mode mark `infer_args`.

After generic args are gathered, `maybe_insert_elided_lifetimes_in_path()` prepends resolver-provided hidden lifetimes unless the segment used parenthesized sugar or already has explicit lifetimes. The segment's resolution and HIR id are then lowered and packaged with optional `GenericArgs`.

## Dependencies

The file depends on AST path and generic argument structures, HIR path/generic structures, resolver `PartialRes`, `LifetimeRes`, `DefKind`, `Res`, `TyCtxt` trait-kind queries, lang items, feature diagnostics, `StashKey` for return type notation diagnostics, spans and symbols, and local error types for async bounds, generic parentheses, and return type notation.

It uses common helpers from `lib.rs`: `lower_ty_alloc()`, `lower_generic_arg()`, `lower_assoc_item_constraint()`, `lower_lifetime_hidden_in_path()`, `lower_res()`, `expect_full_res()`, `lower_node_id()`, `next_id()`, `ty_path()`, `mark_span_with_reason()`, and arena allocation.

## Integration Points

`item.rs`, `pat.rs`, expression lowering, type lowering, and const lowering all call `lower_qpath()` for paths in their respective contexts. Import lowering calls `lower_use_path()`. Generic lowering in `lib.rs` relies on `lower_angle_bracketed_parameter_data()`, `assoc_ty_binding()`, and associated item constraint lowering.

The HIR produced here is consumed by type checking, trait resolution, associated item projection handling, import resolution, lifetime diagnostics, feature gates for async function traits and return type notation, and HIR pretty-print/debug tooling.

## Risks

Qualified and type-relative paths are easy to mis-shape. The `proj_start` calculation must match resolver `unresolved_segments()`, or associated type chains such as `Vec<T>::IntoIter::Item::method` will build the wrong nested HIR type.

Generic argument mode selection is context-sensitive. Parenthesized syntax is valid for function-trait sugar, invalid for ordinary generic types, and reused for return type notation diagnostics; mixing these modes can either miss diagnostics or emit duplicates.

Elided lifetime insertion depends on resolver anchors and precise spans. Incorrect insertion order or span classification can break lifetime elision diagnostics and HIR generic argument ordering.

Async bound remapping depends on trait-kind queries and lang items. Non-Fn traits with `async` need diagnostics, while valid async function trait paths need internal feature allowances on the right desugared spans.

## Test and Build Signals

Targeted tests should cover simple resolved paths, fully qualified paths, type-relative associated item chains, paths in pattern and const contexts, nested generic arguments with `impl Trait`, elided lifetimes in paths with and without angle brackets, function-trait parenthesized sugar, invalid parenthesized generic syntax suggestions, return type notation diagnostics, `async Fn*` bounds, and import paths across namespaces.

Build and validation signals include coherent HIR dumps for projection chains, no unexpected `span_bug!` in lifetime insertion or projection handling, correct feature diagnostics on nightly/stable configurations, and successful type checking of lowered associated type constraints such as `Output = T`.
