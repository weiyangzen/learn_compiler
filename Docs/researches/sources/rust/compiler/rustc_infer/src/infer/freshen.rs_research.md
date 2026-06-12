# Research: sources/rust/compiler/rustc_infer/src/infer/freshen.rs

## Purpose

This file implements type freshening: replacing unresolved inference variables with stable fresh placeholders for internal cache keys. It summarizes what inference currently knows without committing new inference state, especially for trait matching and selection caching.

## Important APIs/data structures

- `TypeFreshener<'a, 'tcx>` is a `TypeFolder` over an `InferCtxt`.
- `ty_freshen_map` and `const_freshen_map` preserve identity: the same unresolved inference variable maps to the same fresh type or const during one fold.
- `freshen_ty` and `freshen_const` allocate monotonically numbered fresh values.
- `fold_region` erases most non-bound regions to `re_erased`, while preserving bound and error regions.
- `fold_infer_ty` resolves known type/int/float variables or generates fresh unresolved stand-ins.

## Control flow

Freshening starts with `TypeFreshener::new`, then `TypeFolder` methods recursively fold a value. Types without inference variables or erasable regions are returned unchanged. For type variables, the folder probes the current type-variable table; known values are recursively freshened, unknown roots become `FreshTy`, `FreshIntTy`, or `FreshFloatTy`. Const inference variables follow the same pattern through the const unification table. Already freshened infer kinds, placeholders, and unexpected bound values are treated as internal bugs.

## Dependencies

The implementation depends on `InferCtxt` for access to unification tables, `rustc_middle::ty` folding traits, `FxHashMap` for variable-to-fresh-value maps, and `rustc_middle::bug` for invalid internal states.

## Integration points

Freshened values are used where inference-dependent values must participate in equality or hashing without leaking unresolved compiler internals. The module is re-exported from `infer/mod.rs` as `TypeFreshener`, making it available to trait selection and other inference clients.

## Risks

Freshened values must not be shown to users; the file comments explicitly warn that they are cache artifacts. Region erasure intentionally ignores most region relationships, so using freshened values for semantic checks beyond cache matching can be unsound or imprecise. Closure freshening is noted as hacky in the file comments, making closure cache-key regressions a sensitive area.

## Test/build signals

There are no local tests in this file. Good signals are trait-selection cache tests, closure trait matching tests, and debug assertions that catch attempts to freshen already freshened, bound, or placeholder inference data.
