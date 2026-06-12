# Research: sources/rust/compiler/rustc_type_ir/src/walk.rs

## Purpose

`walk.rs` provides `TypeWalker`, an iterator over generic type substructure. It performs a pre-order stack traversal over `GenericArg` trees, deduplicates repeated subtrees, and intentionally does not track region binder depth.

## Important APIs and Data Structures

- `TypeWalker<I>` holds a small stack of `I::GenericArg`, the stack boundary for the last returned subtree, and an `SsoHashSet` of visited generic args.
- `TypeWalker::new(root)` seeds the traversal with one root generic arg.
- `skip_current_subtree()` truncates the stack to skip children that were pushed for the last yielded item.
- The `Iterator` impl yields each unvisited generic arg and pushes its children through `push_inner`.
- `push_inner` expands type, const, and lifetime generic arguments by matching their kinds.
- `push_ty_pat` recursively expands pattern range/or nodes used by pattern types.

## Control Flow

`next()` pops from the stack until it finds an unvisited arg, records the stack length as the last subtree boundary, pushes children in reverse order, and returns the arg. Reverse pushing preserves natural pre-order traversal. Primitive, inference, parameter, bound, placeholder, foreign, error, and lifetime nodes have no children. Compound types push their nested types, consts, regions, object predicates, aliases, ADT/function args, tuple fields, fn pointer inputs/outputs, and unsafe binder contents. Const values push their type; const expressions and unevaluated consts push their args.

## Dependencies

The file depends on `smallvec` for a small inline stack, `tracing::debug`, `SsoHashSet`, inherent type APIs, `Interner`, generic arg/type/const/pattern kinds, and tuple/function/object accessors.

## Integration Points

`TypeWalker` is a lightweight alternative to the visitor framework when callers want an iterator over reachable generic args. It integrates with `TyKind` variants, const kinds, pattern types, dynamic existential predicates, aliases, and function-pointer signatures. Callers that need binder-aware region handling should use `visit.rs` traversal instead.

## Risks

The file warns that binder depth is not tracked; using it for escaping-region-sensitive analysis would be wrong. Deduplication requires `GenericArg` equality/hash semantics to identify repeated subtrees correctly. Adding a new `TyKind`, const kind, or pattern kind requires updating `push_inner`/`push_ty_pat` or traversal will miss children. `skip_current_subtree` depends on the stack boundary recorded by the most recent `next()`.

## Test and Build Signals

Signals include compiler tests for walking nested ADTs, aliases, trait objects, fn pointers, const expressions, and pattern types. Build failures after adding new enum variants should force match updates. Debug traces can help diagnose traversal order when enabled.
