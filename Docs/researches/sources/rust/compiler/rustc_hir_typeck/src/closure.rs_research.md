# Research: sources/rust/compiler/rustc_hir_typeck/src/closure.rs

## Purpose

`closure.rs` implements type checking for HIR closure expressions, coroutine literals, and coroutine closures. Its central job is to derive the callable signature expected by context, merge that with any user-written closure parameter or return annotations, construct the appropriate `Ty` for the closure/coroutine, and invoke function-body checking with the liberated body signature.

The file is also responsible for best-effort inference guidance from `Fn*`, `AsyncFn*`, `Future`, opaque type, dynamic trait object, and inference-variable obligations so closure arguments and returns can be checked with useful expected types.

## Important APIs/Data Structures

- `FnCtxt::check_expr_closure` is the entry point. It receives a `hir::Closure`, expression span, and `Expectation`, then returns the type of the closure expression.
- `ExpectedSig<'tcx>` stores an optional cause span and a `ty::PolyFnSig<'tcx>` inferred from context.
- `ClosureSignatures<'tcx>` carries both `bound_sig`, visible to users of the closure, and `liberated_sig`, used inside the body after late-bound regions are liberated and normalized.
- `FnCtxt::deduce_closure_signature` inspects the expected type and returns an optional expected signature plus optional `ty::ClosureKind`.
- `FnCtxt::sig_of_closure`, `sig_of_closure_no_expectation`, and `sig_of_closure_with_expectation` select and construct the closure signature.
- `FnCtxt::supplied_sig_of_closure` lowers user-supplied closure argument and return types via `HirTyLowerer` and records canonicalized user-provided signatures in `typeck_results`.
- `FnCtxt::deduce_future_output_from_obligations` and `deduce_future_output_from_projection` recover the sugared output type of async function bodies from `Future::Output` obligations.

## Control Flow

`check_expr_closure` first obtains the HIR body and closure `LocalDefId`, then tries to turn the downward `Expectation` into a signature and closure kind using `deduce_closure_signature`. It then calls `sig_of_closure` to compute both the bound external signature and liberated internal signature.

For ordinary closures, the file tuple-wraps the arguments for the `extern "rust-call"` representation, chooses a closure-kind type from expectation or a fresh inference variable, builds `ty::ClosureArgs`, and returns `Ty::new_closure`.

For coroutine literals, it computes resume, yield, return, kind, and upvar tuple types. Generator-like coroutines get a sized yield type variable, async coroutines yield `()`, and async generators wrap the yield type in `Poll<Option<Y>>`. It then builds `ty::CoroutineArgs` and returns `Ty::new_coroutine`.

For coroutine closures, the code builds `ty::CoroutineClosureArgs`, derives a coroutine output type through the coroutine-closure signature, and rewrites the liberated body signature so the body returns the synthesized coroutine type. Async coroutine closures use the closure return annotation as the future output and yield `()`, while generator closures return unit and infer their yielded item.

After constructing the closure expression type, `check_expr_closure` calls `check_fn` with a fresh nested `FnCtxt`, the liberated signature, optional `CoroutineTypes`, the HIR declaration, the body owner, and the body.

Signature deduction proceeds through expected-type cases: opaque self bounds, dynamic trait projection bounds, inference-variable obligations, and function pointers. Projection-based deduction recognizes `FnOnce::Output`, `AsyncFnOnce::Output`, and the older `FnOnce -> Fut` plus `Fut: Future<Output = T>` async-closure pattern.

## Dependencies

This module depends heavily on `rustc_middle::ty` for closure, coroutine, binder, function signature, alias, predicate, and type visitor machinery. It uses `rustc_infer` for inference results, fresh variables, opaque type definition behavior, and obligation handling. It uses `rustc_trait_selection::traits::elaborate` and obligation inspection to discover `Fn`, `AsyncFn`, and `Future` projections.

Local dependencies include `FnCtxt`, `Expectation`, `CoroutineTypes`, and `check_fn` from sibling modules. It also uses `HirTyLowerer` to lower user-written HIR types and `LangItem` lookups for `FnOnce::Output`, `AsyncFnOnce::Output`, `Future`, `Poll`, and `Option`.

## Integration Points

`check_expr_closure` is integrated into expression type checking and produces the typed closure or coroutine expression used by later phases. It writes to `typeck_results.user_provided_sigs`, which later checks such as privacy rely on.

The closure-kind inference variable produced here is intentionally constrained later by upvar inference. The tupled upvars type, coroutine captures-by-reference type, and coroutine upvars type are also placeholders for later capture analysis.

The module interfaces with return coercion for async function bodies through `self.ret_coercion`, because async function bodies are checked as coroutines but must recover the declared output type from the enclosing function's opaque future obligations.

## Risks

Expected-signature deduction is best-effort and can interact subtly with trait solver behavior. The new solver path deliberately normalizes indirectly through an inference variable and rejects signatures mentioning the expected closure type to avoid occurs-check failures.

Merging expected signatures with user annotations uses equality after instantiating/lowering binders. On obvious failures it falls back to the supplied signature to improve diagnostics, so changing this path can alter error quality and inference behavior.

Coroutine closure construction has several fresh inference variables that are constrained later. Incorrect assumptions here can surface as delayed upvar-analysis or borrow-checking issues rather than local errors.

Async closure support includes compatibility logic for old `FnOnce -> Future` bounds. That path can guide argument inference even when it cannot find a concrete future output, by introducing a fresh output variable.

## Test/Build Signals

Relevant signals include compiler UI tests for closure signature inference, closure argument-count mismatches, closure annotations under `Fn*` bounds, async closure `AsyncFn*` and `FnOnce -> Future` bounds, generators/async generators, async function body return inference, and upvar/capture inference.

Build-sensitive areas are typeck tests that exercise the old and next trait solvers, because this file has solver-specific code in signature deduction and future-output recovery. Diagnostics should be checked for both correct primary errors and absence of spurious occurs-check or projection-related failures.
