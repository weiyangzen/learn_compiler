# Research: sources/rust/compiler/rustc_const_eval/src/const_eval/fn_queries.rs

## Purpose
This file provides query implementations that classify function-like HIR definitions by constness and determine whether a const fn is promotable.

## Important APIs/Data Structures
- `constness` returns `rustc_hir::Constness` for constructors, functions, impls, trait methods, closures, and foreign functions.
- `is_promotable_const_fn` checks `tcx.is_const_fn` plus const stability metadata.
- `provide` installs both providers into `rustc_middle::query::Providers`.

## Control Flow
`constness` matches the local HIR node for the requested definition. Tuple constructors are const, foreign functions are not, closures use their declared constness and emit an error if `const` appears outside a const context, impl methods inherit constness from their impl when appropriate, and trait methods honor `#[rustc_non_const_trait_method]` before falling back to the trait definition. Unsupported nodes produce a span bug. Promotability first requires a const fn, then reads const stability and returns its `promotable` bit, with a debug assertion that promotable const fns are safe.

## Dependencies
The file depends on HIR node shapes, constness attributes, `TyCtxt` HIR accessors, const stability lookup, and query provider registration.

## Integration Points
Const checking, CTFE call validation, promotion, and stability checks use these providers through queries such as `tcx.constness`, `tcx.is_const_fn`, and `tcx.is_promotable_const_fn`.

## Risks
The provider is sensitive to HIR shape changes for impls, closures, and trait items. Misclassifying constness can either reject legal const calls or allow non-const execution to reach CTFE. The const-closure diagnostic has side effects inside a query, so span and parent-context correctness matter.

## Test/Build Signals
Signals include tests for const trait methods, inherent const impls, const closures inside/outside const contexts, foreign functions in const contexts, and promotable const fn stability. Compile-time failures would likely be query span bugs for newly introduced HIR node kinds.
