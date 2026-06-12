# Research: sources/rust/compiler/rustc_middle/src/mir/interpret/queries.rs

## Purpose

`queries.rs` adds high-level constant-evaluation convenience methods to `TyCtxt`. These methods resolve constants to `GlobalId`s, normalize/erase query inputs for caching, call the raw const-eval queries, and adapt valtree creation failures into type-checking-facing results.

## Important APIs and Data Structures

- `TyCtxt::const_eval_poly` evaluates a const-like `DefId` without concrete generic substitutions.
- `TyCtxt::const_eval_poly_to_alloc` evaluates the same style of constant to an allocation result.
- `TyCtxt::const_eval_resolve` resolves a MIR `UnevaluatedConst` in a `TypingEnv` and evaluates it to a `ConstValue`.
- `TyCtxt::const_eval_resolve_for_typeck` resolves a type-level unevaluated constant and returns a nested `ConstToValTreeResult`.
- `TyCtxt::const_eval_instance` evaluates a concrete `Instance`.
- `TyCtxt::const_eval_global_id` and `const_eval_global_id_for_typeck` are the shared query-entry wrappers around raw evaluation.

## Control Flow

Polymorphic evaluation builds identity generic arguments for the item, creates a raw `Instance`, wraps it in `GlobalId`, derives a post-analysis typing environment, and invokes the global-ID evaluation path. Resolution-based evaluation first rejects inference variables, then calls `ty::Instance::try_resolve`; successful resolution evaluates the resulting instance, unresolved generics become `ErrorHandled::TooGeneric`, and resolution errors become already-reported non-const-eval errors.

The global-ID wrappers erase and anonymize regions after normalizing the typing environment, improving query cache sharing because CTFE should not depend on lifetimes. When the use-site span is not dummy, they call the query through `tcx.at(span)` and patch spans back into errors. The type-checking valtree path distinguishes unsupported valtree types, reports oversized/invalid valtree diagnostics at the use site, and forwards already-handled evaluation errors.

## Dependencies

The file depends on `rustc_hir::DefKind`, `DefId`, lint emission, spans, tracing, interpret result aliases, `GlobalId`, `ReportedErrorInfo`, `ValTreeCreationError`, `mir::UnevaluatedConst`, and `crate::ty` APIs for instances, generic args, typing environments, const-to-valtree results, and visitation for inference/generic parameter checks.

## Integration Points

These methods are called by type checking, const evaluation, MIR constant handling, and normalization paths that need to force constants. They integrate with raw queries such as `eval_to_const_value_raw`, `eval_to_allocation_raw`, and `eval_to_valtree`, and with `mir_for_ctfe` to emit `CONST_EVALUATABLE_UNCHECKED` for legacy generic-const behavior.

## Risks

The code deliberately rejects inference variables because plain `try_resolve` cannot handle them. Passing an imprecise span loses use-site diagnostics. The lint in `const_eval_resolve_for_typeck` is intentionally restricted to anonymous consts and nontrivial polymorphic MIR; widening it can create false compatibility warnings. Region erasure is a cache invariant and should remain valid only because constant evaluation ignores lifetimes.

## Test and Build Signals

Useful signals include const-eval UI tests for generic, unresolved, and already-reported constants; type-checking tests for valtree conversion failures; lint tests for `CONST_EVALUATABLE_UNCHECKED`; and query-cache/incremental tests confirming that region-erased inputs do not change observable behavior.
